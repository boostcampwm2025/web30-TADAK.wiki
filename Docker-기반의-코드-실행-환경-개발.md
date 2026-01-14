- 작성일: 2026.01.15
- 작성자: 김다연 

> 선행 되어야할 지식
- 도커 스토리지
- 바인드 마운트 / 도커 볼륨
- stdio **(Standard I/O)**

> 아키텍처 구성의 배경

채점 서버로부터 문제 정보, 사용자 제출 코드 등의 정보를 저장하기 위해 도커 스토리지에 저장하기로 했다. 

하지만 도커 스토리지에 저장하는 방식에 대한 이해가 팀원끼리 일치하지 않았고, 어떤 부분이 달랐는지 짚고 넘어가기 위해 '도커 스토리지' 개념에 대한 정리를 진행했다.

그리고 해당 내용을 바탕으로 어떤 도커 스토리지 방식을 사용할지 선택하게 되었다.

## 도커 스토리지(Docker Storage)
컨테이너는 기본적으로 **휘발성**이기 때문에 데이터를 **영구적**으로 저장하기 위해 컨테이너에 **외장 하드**를 연결한다. 이것이 바로 **도커 스토리지(볼륨)** 이다.

### 도커 스토리지 종류
넓은 의미에서 도커 스토리지(Docker Storage)라고 하면 데이터를 저장하는 모든 방법을 말한다.
그 안에는 3가지 종류가 있다.

**도커 스토리지 (부모 개념)** 

├── 1. **바인드 마운트 (Bind Mount)** : 내 컴퓨터 폴더를 직접 연결 (개발용으로 권장)

├── 2. **도커 볼륨 (Docker Volume)** : 도커가 알아서 관리하는 저장소 (배포용으로 권장) 

└── 3. **tmpfs 마운트** : 메모리에만 저장하고 끄면 사라짐 (임시 파일용)

그래서 보통 '도커 스토리지를 쓴다'라고 하면 문맥에 따라 "데이터를 영구 저장한다."는 뜻으로 쓰이기도 하고, 좁은 의미로 "도커 볼륨 기능을 쓴다"는 뜻으로 쓰이기도 한다.

도커 볼륨으로 사용하게 된다면 볼륨을 먼저 생성하고 임시 컨테이너를 띄워서 그 안에 데이터를 밀어넣는 작업이 필요하다.
- **생성**: `docker volume create judge-data`
- **데이터 넣기**: `docker run --rm -v $(pwd)/judge-data:/src -v judge-data-vol:/dst alpine cp -r /src/* /dst/`
- **실행**: `docker run -v judge-data:/app/data ...`
- **확인**: `docker run --rm -v judge-data:/data alpine cat /data/output.txt`

### 바인드 마운트 vs 도커 볼륨
위의 내용처럼 도커 볼륨의 경우 초기 세팅과 데이터 세팅이 번거롭고, 내용을 확인할 때에도 명령어를 매번 거쳐야한다.

따라서 개발 환경에서 도커 볼륨을 쓰면 불편한 점이 생기기 때문에 바인드 마운트를 선호한다.

| 특징         | 바인드 마운트 (Bind Mount)                                 | 도커 볼륨 (Docker Volume)                                       |
| ---------- | ---------------------------------------------------- | ----------------------------------------------------------- |
| **저장 위치**  | **내 컴퓨터의 특정 폴더**  <br>(예: `/Users/kim/project/data`) | **도커가 관리하는 격리된 공간**  <br>(예: `/var/lib/docker/volumes/...`) |
| **관리 주체**  | **사용자 (나)**                                          | **Docker 데몬**                                               |
| **접근성**    | **매우 쉬움**  <br>(VS Code, 탐색기에서 바로 보임)                | **어려움**  <br>(전용 명령어를 써야 보임)                                |
| **이식성**    | **낮음**  <br>(파일 경로가 OS마다 달라서 불편함)                    | **높음**  <br>(어떤 OS든 볼륨 이름만 알면 됨)                            |
| **성능**     | 파일 시스템에 따라 다름                                        | 도커에 최적화되어 있어 일반적으로 더 빠름                                     |
| **주 사용처**  | **개발 단계**  <br>(코드 수정, 로그 확인용)                       | **운영/배포 단계**  <br>(DB 저장, 백업, 안전한 데이터 보관)                   |
| **명령어 예시** | `-v $(pwd)/judge-data:/app/data...`                  | `-v judge-data:/app/data...`                                |

### 도커 스토리지 방식에 대한 논의 결과 
1차 논의 결과로 개발 환경에서는 개발 편의성을 위해 바인드 마운트 방식으로 하고, 배포 환경에서는 단일 Named Volume 방식으로 하기로 했다. 

그런데 준섭님이 제기한 문제점으로 인해 모든 환경에서 바인드 마운트 방식으로 구조적 통일을 하도록 결정했다.

- 하나의 볼륨 안에서 폴더별 RO/RW 권한 분리는 기본적으로 불가능
- 보안 이슈 발생 가능 
- 이를 해결하기 위한 볼륨을 2개로 분리하는 방식은 오히려 복잡

배포 서버에서도 복잡한 Named Volume 대신 그냥 바인드 마운트를 쓰면 **개발 환경과 배포 환경이 100% 동일한 구조가 되고, 보안 문제도 완벽하게 해결**된다. 

```
docker run --rm \
  -v judge-data:/app/data:ro \  <-- 안전!
  -v judge-data/submissions/${submissionId}:/app/output:rw \ <-- 안전!
  ...
```

따라서 **judge-data** 폴더를 **바인드 마운트**로 개발하고, 실행환경에 따라 docker run 명령어의 -v의 옵션을 바꾸도록 하겠다!

### 컴퓨터 폴더와 도커가 어떻게 직접 연결되는걸까?

바인드 마운트로 내 컴퓨터의 특정 폴더를 읽어서 **도커 컨테이너 내부 경로**에 연결한다.

그럼 컨테이너가 `/app/output`에 파일을 쓰면 내 컴퓨터의 `1024` 폴더에 파일이 나타난다.
`docker run --rm ...`
1. **`-v $(pwd)/judge-data:/app/data:ro`**
    - **내 컴퓨터:** `$(pwd)/judge-data` (현재 폴더의 judge-data)
    - **컨테이너:** `/app/data`
    - **행동:** "내 컴퓨터의 `judge-data` 폴더를 컨테이너의 `/app/data` 폴더인 것처럼 연결해줘! 단, 컨테이너는 읽기만 가능해(ro)."
2. **`-v $(pwd)/judge-data/submissions/1024:/app/output:rw`**
    - **내 컴퓨터:** `.../submissions/1024` (1024번 제출 폴더)
    - **컨테이너:** `/app/output`
    - **행동:** "내 컴퓨터의 `1024` 폴더를 컨테이너의 `/app/output` 폴더인 것처럼 연결해줘! 읽고 쓰기 다 가능해(rw)."

---

## 코드 실행 스크립트 개발 (함수형 실행)
사용자가 입출력 로직을 직접 짜지 않고, solution 함수만 작성하면 되는 '프로그래머스 스타일'로 실행 환경을 구성했다.

### run.js와 wrapper.js를 연결하는 주요 역할
1. **stdin(표준 입력) 📥**
- 역할: 외부에서 프로그램 안으로 데이터를 밀어 넣어주는 통로
- run.js가 테스트 케이스 입력값을 `stdin`으로 던져준다. 그러면 wrapper.js는 `fs.readFileSync(0)`를 통해 입력값을 받아낸다.
2. **stdout(표준 출력) 📤**
- 역할: 프로그램이 처리한 결과물을 외부로 내보내는 통로
- wrapper.js에서 유저의 함수가 리턴한 값을 `process.stdout.write()`를 통해 내보낸다. 그러면 밖에서 대기하던 run.js가 이 결과물을 낚아채서 `output.txt`로 저장한다.
3. **stderr(표준 에러) 🚨**
- 역할: 정상 결과가 아닌, 에러 메시지나 경고만 따로 내보내는 통로
- 유저 코드가 실행 중에 터지거나 문제가 생기면 `process.stderr.write()`로 에러 내용을 보낸다. run.js는 이를 감지하여 `error.txt`로 저장한다.

#### 코드
부모(run.js)와 자식(wrapper.js) 사이의 **'대화 채널'** 을 설정하는 코드이다.

리눅스 시스템 용어로 **`stdio`** **(Standard I/O)** 설정이라고 부르며, 배열 형식으로 3가지 기본 통로를 설정한다.

결과물을 변수에 담아서 파일로 저장해야되기 때문에 반드시 'pipe' 설정을 통해 데이터를 가로챌 수 있는 상태로 만들어야 한다.
```jsx
const child = spawn(
      'node',
      [
        `--max-old-space-size=${memoryLimit}`, // V8 메모리 제한 옵션
        wrapperPath,
        solutionFile,
      ],
      {
        stdio: ['pipe', 'pipe', 'pipe'], // stdin, stdout, stderr를 부모와 연결
      },
    );
```
#### 1. 관리자(run.js) 실행
> 명령어: `node run.js 1024` (Docker 실행시 인자로 ${submissionId} 전달)

- **환경 감지 및 경로 설정(바인드 마운트):**
	- `IS_DOCKER` 환경변수를 확인하여 경로를 자동 설정
	- **로컬**: `../../../judge-data` 하위폴더에서 `submissionId`를 사용해 직접 경로 탐색
	- **Docker**: 고정된 경로(`/app/data`, `/app/output`)를 사용하여 보안을 강화
- **폴더 자동 생성**: 실행할 결과를 저장할 폴더가 없으면 `fs.mkdirSync`를 통해 자동으로 생성하여 실행 안정성을 확보
- **메타데이터 및 케이스 로드**:
	-  meta.json의 실행 타입(TEST/SUBMISSION)에 따라 test.json / submission.json 로드
- **격리된 자식 프로세스 실행**:
	- 각 테스트 케이스마다 `spawn`을 사용하여 독립된 공간 생성
	- 자식 프로세스 실행 시 유저 코드를 직접 실행하지 않고 `node wrapper.js solution.js` 형태로 실행하여 주도권 확보
	- 대상(1024번) 폴더 안에서 유저 코드(solution)을 실제로 실행
	- `node --max-old-space-size=256 /runner/wrapper.js /app/output/solution.js`

#### 2. 실행 래퍼(wrapper.js) 실행
> 명령어: `node /runner/wrapper.js /app/output/solution.js`(run.js 내부 spawn에 의해 실행)

- 유저 코드 로드: `process.argv[2]`로부터 받은 경로를 통해 유저의 코드를 문자로 읽어온다.
- **샌드박스(VM) 실행**: 
	- `vm.createContext(context)`: context 객체(console, progress 등이 담긴 객체)를 전역 공간으로 지정
	- `vm.runInContext(userCode, context)`: 사용자 코드 문자열을 실행한다. context 객체에 `function solution()` 프로퍼티가 자동으로 생긴다.
	- **격리성**과 **자유도**를 보장
- **표준 스트림 대화**:
	- 입력(stdin): run.js로부터 받은 테케 입력값을 solution 함수의 인자로 전달
	- 출력(stdout): 함수의 `return` 값을 `stdout`으로 출력한다. run.js는 이를 받아 output.txt로 저장
	- 에러(stderr): 런타임 에러 발생 시 콜스택을 잡아 에러 출력으로 내보내다. run.js는 이를 error.txt로 저장

#### [참고] 상태 코드 규격 (pubsub.ts 기준)
채점 결과는 상위 서비스와의 통신을 위해 다음 규격을 따른다.
- ACCEPTED: 실행 성공 (정답 여부 확인 전)
- RUNTIME_ERROR: 실행 중 에러 발생
- TIME_LIMIT_EXCEEDED: 시간 초과
- OUTPUT_LIMIT_EXCEEDED: 출력값 비상식적 과다 (1MB 초과)
- INTERNAL_ERROR: 시스템 내부 오류로 실행 실패

#### 관련 PR: https://github.com/boostcampwm2025/web30-TADAK/pull/134
