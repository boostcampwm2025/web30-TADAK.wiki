- 작성일: 2026.02.02
- 작성자: 김다연

### 개요
<img width="578" height="470" alt="image" src="https://github.com/user-attachments/assets/8f775bc0-e8c9-467e-bc2a-151f39f0fe9d" />

네이버 클라우드의 IDS(침입 탐지 시스템)에서 비정상적인 접근 시도가 감지됐다는 메일이 왔습니다.

다행히 Bruteforce를 통해 로그인 시도만 하고 서버가 뚫리진 않아서 서버가 다운되진 않았었습니다.

> **어떤 점이 취약한가요?**

- 기본 포트 사용: 22번은 SSH의 표준 포트이므로 공격의 첫 번째 타겟이 됩니다.
- 비밀번호 인증: 만약 쉬운 비밀번호를 사용 중이라면, 수만 번의 시도 끝에 결국 뚫릴 가능성이 큽니다.
- 루트 계정 노출: root 계정은 모든 서버에 공통으로 존재하므로, 아이디를 알아낼 필요도 없이 비밀번호만 맞추면 됩니다.

> **이 공격이 얼마나 치명적인가요?**

공격자가 SSH 로그인을 성공하면 다음 작업들이 가능해집니다.
- 데이터 유출: 데이터베이스 정보, 소스 코드, 사용자 개인정보 등을 탈취합니다.
- 시스템 장악: 서버를 랜섬웨어에 감염시키거나, 모든 파일을 삭제할 수 있습니다.
- 2차 공격 기지: 해당 서버를 좀비 PC로 만들어 다른 곳을 공격하는 데 사용합니다. 이 경우 고객님이 공격자로 오해받을 수 있습니다.

> **왜 해결해야하나요?**

현재는 공격 시도(Bruteforce) 단계이지만, 보안 설정을 강화하지 않으면 언젠가는 성공하게 될 것이라고 생각이 들어 **서버 해킹 전에 보안 강화** 작업이 반드시 필요하다고 판단했습니다.

> **원인부터 알아보자. 왜 발생했을까?**

현재 서버의 **SSH 서비스(기본 22번 포트)**가 인터넷 전체(0.0.0.0/0)에 공개되어 있기 때문입니다. 해커들은 자동화된 봇(Bot)을 이용해 전 세계의 IP를 스캔하며, 22번 포트가 열려 있는 서버를 찾아 끊임없이 로그인을 시도합니다.

### 해결책: 호스트 서버 보안 강화

#### 1. SSH 서비스 보안 강화
- 포트 변경: 기존 22번 포트에서 2022번 포트로 변경 완료.
- ACG 설정: 네이버 클라우드 ACG에서 22번 포트 차단 및 2022번 포트 허용 완료.
- 자동화된 스캔 공격의 99%를 차단합니다.

#### 2. 침입 차단 시스템 (Fail2ban)
- 기능: 포트 2022번에 대해 10분 내 5회 이상 로그인 실패 시 해당 IP를 1시간 동안 자동으로 차단합니다.
- 확인 명령어: `sudo fail2ban-client status sshd`
- 아래 명령어를 쳤을 때 Currently banned: 0 같이 상태가 잘 출력된다면 정상입니다.

```
Status for the jail: sshd
|- Filter
|  |- Currently failed:	1
|  |- Total failed:	7
|  `- Journal matches:	_SYSTEMD_UNIT=sshd.service + _COMM=sshd
`- Actions
   |- Currently banned:	0
   |- Total banned:	0
   `- Banned IP list:
```

#### 3. 방화벽 (UFW)
상태: 현재 inactive (접속 안정성을 위해 비활성 상태 유지, 필요 시 활성화 가능)

#### 4. SSH 키 기반 접속 설정
비밀번호를 알아도 열쇠(Key)가 없으면 절대 들어올 수 없습니다.

### 세부 설정 내용

#### 서버에 설정 적용하기

- 서버에 파일 생성: `nano harden_server.sh`

```
#!/bin/bash
# =================================================================
# 네이버 클라우드 서버 보안 강화 스크립트 (SSH Bruteforce 대응)
# =================================================================
# 주의: 이 스크립트는 sudo 권한으로 실행해야 합니다.
# 사용법: sudo bash harden_server.sh
NEW_SSH_PORT=2022
echo "[1/5] 패키지 업데이트 및 필수 도구 설치..."
sudo apt-get update
sudo apt-get install -y fail2ban ufw
echo "[2/5] SSH 구성 변경 (기본 포트 22 -> $NEW_SSH_PORT)..."
# SSH 포트 변경
sudo sed -i "s/^#Port 22/Port $NEW_SSH_PORT/" /etc/ssh/sshd_config
sudo sed -i "s/^Port 22/Port $NEW_SSH_PORT/" /etc/ssh/sshd_config
# Root 로그인 비활성화
sudo sed -i "s/^#PermitRootLogin.*/PermitRootLogin no/" /etc/ssh/sshd_config
sudo sed -i "s/^PermitRootLogin.*/PermitRootLogin no/" /etc/ssh/sshd_config
# 비밀번호 인증 비활성화 (SSH 키 필수)
# 주의: 실행 전 반드시 SSH 키 접속이 되는지 확인해야 합니다.
sudo sed -i "s/^#PasswordAuthentication.*/PasswordAuthentication no/" /etc/ssh/sshd_config
sudo sed -i "s/^PasswordAuthentication.*/PasswordAuthentication no/" /etc/ssh/sshd_config
echo "[3/5] UFW 방화벽 설정..."
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow $NEW_SSH_PORT/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 3000/tcp
sudo ufw allow 4000/tcp
echo "y" | sudo ufw enable
echo "[4/5] Fail2ban 설정 (SSH 보호)..."
cat <<EOF | sudo tee /etc/fail2ban/jail.local
[sshd]
enabled = true
port = $NEW_SSH_PORT
filter = sshd
logpath = /var/log/auth.log
maxretry = 5
bantime = 1h
findtime = 10m
EOF
sudo systemctl restart fail2ban
echo "[5/5] SSH 서비스 재시작..."
sudo sshd -t # 설정 파일 문법 검사
if [ $? -eq 0 ]; then
    sudo systemctl restart ssh
    echo "==============================================================="
    echo "보안 강화가 완료되었습니다!"
    echo "새로운 SSH 포트: $NEW_SSH_PORT"
    echo "비밀번호 인증: 비활성화 (SSH 키 필요)"
    echo "Fail2ban: 활성화 (5회 실패 시 1시간 차단)"
    echo "==============================================================="
    echo "중요: 현재 터미널을 종료하지 마세요!"
    echo "새 터미널 창에서 [ssh -p $NEW_SSH_PORT user@ip] 명령어로 접속되는지"
    echo "반드시 먼저 확인한 후에 현재 창을 종료하시기 바랍니다."
else
    echo "SSH 설정 파일에 오류가 있습니다. 변경 사항을 확인해 주세요."
fi
```

- 보안 강화 스크립트 실행: `sudo scripts/harden_server.sh`

- 방화벽(UFW) 일단 끄기 (접속 확보를 위해): `sudo ufw disable`
- SSH 포트 변경 강제 수동 적용: 
```
# SSH 소켓 서비스가 있는지 확인 (있다면 이걸 수정해야 합니다)
sudo systemctl stop ssh.socket
sudo systemctl disable ssh.socket
```
- SSH 재시작: `sudo systemctl restart ssh`
- 로컬에서 2022 포트로 접속 시도: `ssh -p 2022 root@223.130.160.245`

#### SSH 키(Key) 기반 접속 설정
```
ssh-copy-id -p 2022 root@223.130.160.245
(서버 비밀번호를 한 번만 입력하면 등록이 완료됩니다.)
```
