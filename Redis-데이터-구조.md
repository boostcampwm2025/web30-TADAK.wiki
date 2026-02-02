# Redis 데이터 구조

## 개요

TADAK에서 Redis는 실시간 데이터 관리를 위해 사용됩니다. 매칭 대기열, 배틀 상태, 방 정보 등 빠른 읽기/쓰기가 필요한 데이터를 저장합니다.

---

## 키 구조 요약

| Key Pattern | Type | 용도 | TTL |
|-------------|------|------|-----|
| `matching:queue` | Sorted Set | 매칭 대기열 | - |
| `matching:user:{userId}` | Hash | 대기 유저 상세 정보 | 2시간 |
| `matching:recent_wait_times` | List | 최근 매칭 대기 시간 기록 | - |
| `matching:active_battles` | Set | 진행 중인 배틀 ID 목록 | - |
| `battle:{battleId}` | String (JSON) | 배틀 상태 정보 | 2시간 |
| `battle:room:{roomId}` | String | roomId → battleId 매핑 | 2시간 |
| `room:{roomId}:info` | String (JSON) | 방 정보 | 2시간 |

---

## 상세 구조

### 1. 매칭 대기열

#### `matching:queue` (Sorted Set)

매칭 대기 중인 유저 목록. score는 대기 시작 timestamp로, 오래 기다린 유저 우선 매칭에 활용됩니다.

```
Key: matching:queue
Type: Sorted Set
Score: timestamp (밀리초)
Member: userId
```

```redis
ZADD matching:queue 1706745600000 "user-123"
ZADD matching:queue 1706745610000 "user-456"

# 대기 시간 순 조회
ZRANGE matching:queue 0 99
```

---

#### `matching:user:{userId}` (Hash)

매칭 대기 중인 유저의 상세 정보를 저장합니다.

```
Key: matching:user:{userId}
Type: Hash
TTL: 3600초 (1시간)
```

| Field | Type | 설명 |
|-------|------|------|
| `userId` | string | 유저 ID |
| `username` | string | 유저명 |
| `rating` | string | 레이팅 (숫자를 문자열로 저장) |
| `tier` | JSON string | 티어 정보 `{"tier": "Gold", "division": 2}` |
| `socketId` | string | WebSocket 연결 ID |
| `waitingSince` | ISO string | 대기 시작 시간 |
| `status` | string | 상태: `WAITING` / `MATCHED` / `IN_ROOM` |
| `myRate` | JSON string | 전적 `{"win": 10, "lose": 5, "draw": 1, "winRate": 62.5}` |
| `avatarUrl` | string | 프로필 이미지 URL |
| `opponentId` | string | 매칭된 상대 ID (MATCHED 상태일 때) |
| `roomId` | string | 배정된 방 ID (MATCHED 상태일 때) |
| `matchedAt` | ISO string | 매칭 완료 시간 |
| `isDelayedNotified` | string | 지연 알림 전송 여부 (`"true"` / `"false"`) |

```redis
HSET matching:user:user-123 userId "user-123" username "홍길동" rating "1520" status "WAITING"
HGETALL matching:user:user-123
```

---

#### `matching:recent_wait_times` (List)

최근 매칭의 평균 대기 시간 계산용. 최근 100개만 유지합니다.

```
Key: matching:recent_wait_times
Type: List
Max Length: 100
```

```redis
LPUSH matching:recent_wait_times 15000  # 15초
LTRIM matching:recent_wait_times 0 99   # 최근 100개만 유지
LRANGE matching:recent_wait_times 0 -1  # 전체 조회
```

---

#### `matching:active_battles` (Set)

현재 진행 중인 배틀 ID 목록. 메인 페이지의 "진행 중인 배틀 수" 표시에 활용됩니다.

```
Key: matching:active_battles
Type: Set
```

```redis
SADD matching:active_battles "battle-abc123"
SCARD matching:active_battles  # 진행 중인 배틀 수
SREM matching:active_battles "battle-abc123"  # 배틀 종료 시 제거
```

---

### 2. 배틀 상태

#### `battle:{battleId}` (String - JSON)

배틀의 전체 상태를 JSON으로 저장합니다.

```
Key: battle:{battleId}
Type: String (JSON)
```

```typescript
interface Battle {
  battleId: string;
  roomId: string;
  problemId: string;
  status: 'waiting' | 'in-progress' | 'finished';
  startedAt: string;        // ISO string
  endsAt: string;           // ISO string
  users: BattleUser[];      // 플레이어 정보 및 진행 상황
  winnerId?: string;
  config: {
    duration: number;       // 배틀 시간 (ms)
  };
}

interface BattleUser {
  oderId: string;
  odername: string;
  odersocketId: string;
  code: string;              // 현재 작성 중인 코드
  progress: number;          // 진행률 (0~100)
  passedTestCases: number;
  totalTestCases: number;
  finalSubmissionId?: string;
}
```

```redis
SET battle:battle-abc123 '{"battleId":"battle-abc123","status":"in-progress",...}'
GET battle:battle-abc123
```

---

#### `battle:room:{roomId}` (String)

roomId로 battleId를 조회하기 위한 매핑입니다.

```
Key: battle:room:{roomId}
Type: String
Value: battleId
```

```redis
SET battle:room:room-xyz789 "battle-abc123"
GET battle:room:room-xyz789  # → "battle-abc123"
```

---

### 3. 방 정보

#### `room:{roomId}:info` (String - JSON)

방의 전체 정보를 JSON으로 저장합니다.

```
Key: room:{roomId}:info
Type: String (JSON)
```

```typescript
interface Room {
  roomId: string;
  title: string;             // 문제 제목
  difficulty: string;        // 난이도
  hostId: string;
  status: 'waiting' | 'in-battle' | 'completed';
  createdAt: string;         // ISO string
  currentPlayers: RoomUser[];
  currentSpectators: RoomUser[];
  settings: {
    maxPlayers: number;
  };
}

interface RoomUser {
  userId: string;
  username: string;
  socketId: string;
  roomId: string;
  role: 'player' | 'spectator';
  avatarUrl: string;
  joinedAt: string;
  stats: {
    wins: number;
    losses: number;
    rating: number;
    tier: { tier: string; division: number };
  };
}
```

```redis
SET room:room-xyz789:info '{"roomId":"room-xyz789","status":"in-battle",...}'
GET room:room-xyz789:info
KEYS room:*:info  # 모든 방 목록 조회
```

---

## 데이터 흐름

```
┌─────────────────────────────────────────────────────────────────┐
│                        매칭 → 배틀 흐름                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. 매칭 시작                                                    │
│     └─ ZADD matching:queue {timestamp} {userId}                 │
│     └─ HSET matching:user:{userId} {...}                        │
│                                                                 │
│  2. 매칭 성공                                                    │
│     └─ ZREM matching:queue {userId1} {userId2}                  │
│     └─ HSET matching:user:{userId} status "MATCHED"             │
│     └─ SET room:{roomId}:info {...}                             │
│     └─ SET battle:{battleId} {...}                              │
│     └─ SET battle:room:{roomId} {battleId}                      │
│     └─ SADD matching:active_battles {battleId}                  │
│     └─ LPUSH matching:recent_wait_times {waitTime}              │
│                                                                 │
│  3. 배틀 진행                                                    │
│     └─ SET battle:{battleId} {...} (코드, 진행률 업데이트)        │
│                                                                 │
│  4. 배틀 종료                                                    │
│     └─ DEL battle:{battleId}                                    │
│     └─ DEL battle:room:{roomId}                                 │
│     └─ SREM matching:active_battles {battleId}                  │
│     └─ DEL matching:user:{userId}                               │
│     └─ SET room:{roomId}:info status="completed"                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```
