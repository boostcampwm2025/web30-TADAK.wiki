- 작성일: 2026.01.18
- 작성자: 김다연
- 관련 PR: [#147](https://github.com/boostcampwm2025/web30-TADAK/pull/147)


### **Nginx(호스트) + Docker Compose(컨테이너) 트래픽 흐름도**

프론트엔드는 Nginx가 직접 서빙하고, 백엔드는 Docker 네트워크로 전달

1. Nginx의 이중 역할
- Static Server: React/Vite 빌드 결과물(dist)을 호스트 경로에서 직접 사용자에게 전달하여 속도가 빠르다.
- Reverse Proxy: /api나 /socket.io 요청을 도커 컨테이너 내부의 NestJS 서버로 안전하게 전달한다.

2. 도커 내부 네트워크
- DB(MySQL, Redis)는 외부로 포트를 개방하지 않고, api와 judge 컨테이너만 접근할 수 있어 보안이 강력하다.


<img alt="GitHub CI_CD GCR Pipeline-2026-01-19-130912" src="https://github.com/user-attachments/assets/fd8156fd-df0d-433e-a86c-d041a915fb15" />

### **CICD 워크플로우 자동 배포 흐름도 (Deployment Flow)**
1. CI/CD의 정합성
- `rsync`와 `docker compose --build` 조합을 통해 프론트엔드와 백엔드 모두 최신 소스 코드가 즉시 반영되도록 설계했다.

<img alt="GitHub CI_CD GCR Pipeline-2026-01-19-131037" src="https://github.com/user-attachments/assets/bf9e9bec-5bd3-44d8-a099-9007a9f27be8" />

---

> https://guide.ncloud-docs.com/docs/server-overview

## NCP 서버 생성
### 1. VPC 생성
- NCP 전체 네트워크 중에서, 내 서버들만 모아둘 수 있는 “가상 네트워크 구역”
- **VPC CIDR 설계는 나중에 되돌리기 거의 불가능**해서 초기에 잡아두는 게 중요

#### IP 주소 범위:
- 이름: port30-vpc
- IP 주소 범위: 10.0.0.0/16 (16은 CIDR)
- 유형 : Normal (웹서버, API 서버용) (Transit은 여러 VPC를 연결할 때만 사용)
> - /16의 장점
	- 서브넷을 환경별로 깔끔하게 분리 가능
	- AZ 확장 / 서비스 확장 여유 충분
	- 나중에 K8s / 컨테이너 도입해도 안전

#### 2. Subnet 생성
- Subnet 이름: port30-subnet
- VPC: port30-vpc (10.0.0.0/16)
- IP 주소 범위: 10.0.0.0/24
- 가용 Zone: KR-1
- Network ACL: port30-vpc-default-network-acl
- Internet Gateway 전용 여부: Y (Public)
- 용도: 일반

#### 3. 서버 생성
- 서버 스펙: vCPU 2EX, Memory 8GB
- 요금제: 시간 요금제 (115KRW/h)
- 서버이름: port30
- 서버개수: 1
- Network Interface: 자동할당
- Storage 설정
    - 기본 10GB 사용
    - 이상은 요금 부과가 되기 때문에 더 필요할 때 늘리는 게 좋아 보임
#### 4. 공인 IP 신청
외부에 서비스를 하기 위해서는 먼저 [공인 IP](https://guide.ncloud-docs.com/docs/ko/server-publicip-vpc) 생성이 필요하다.
- 223.130.160.245
#### 5. ACG 설정 추가
공인 IP 를 이용하여 서버에 접속할 경우, 보안을 위해 ACG 설정이 필수적이다.
ACG 설정을 통해 서버 접속 방식(예) SSH: 22번 포트 / HTTP: 80번 포트)에 맞게 IP/Port Rule 설정을 완료한다.
- 0.0.0.0/0 443
- 0.0.0.0/0 80
#### 6. 관리자 비밀번호 확인
- 서버 이름: port30
- 관리자 이름: root
- 비밀번호:

## 배포 진행
#### 1. ssh 서버 접속
제공된 **관리자 비밀번호**와 **공인 IP**를 통해 서버에 SSH 접속
`ssh root@223.130.160.245`

#### 2. 서버 보안 설정
**Firewall 설정**
- **기본 방화벽 설정**을 추가하여 외부 접근을 제한하고, 필요한 포트만 열어두도록 한다.
- 이미 **ACG에서 443, 80 포트를 열었기 때문에** 서버에 **UFW 방화벽 설정**을 추가로 해주지 않아도 되는 경우도 있지만, **UFW를 활성화**하고 **기본 보안 설정**을 적용하는 것이 좋다.
- **UFW**는 내부 방화벽 규칙을 관리하는 도구이므로, 외부에서 들어오는 트래픽을 더욱 세밀하게 제어하고, 보안을 강화하는 데 유용하다.
```
# UFW 방화벽 설정 
ufw allow 80/tcp 
ufw allow 443/tcp 
ufw allow 22/tcp
ufw enable
```

**서버 보안 업데이트**
- 서버에 최신 보안 패치와 업데이트를 적용
```
apt update && apt upgrade -y    # Ubuntu/Debian 계열
```
#### 3. Ubuntu에서 Docker 설치
**3-1. 필수 패키지 업데이트**
- 시스템 패키지를 최신 상태로 업데이트
```
sudo apt update 
sudo apt upgrade -y
```

**3-2. Docker 설치를 위한 의존성 패키지 설치**
```
sudo apt install apt-transport-https ca-certificates curl software-properties-common -y
```

**3-3. Docker 공식 GPG 키 추가**
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

**3-4. Docker 저장소 추가**
Docker의 **apt** 저장소를 시스템에 추가
```
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

**3-5. Docker 설치, Docker Compose 설치**
저장소를 추가한 후, Docker CE (Community Edition)를 설치
```
sudo apt update 
sudo apt install docker-ce -y

# Docker Compose 설치
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

**3-6. Docker 서비스 확인 및 시작**
**Docker** 서비스를 시작하고, 서비스가 제대로 실행 중인지 확인
```
sudo systemctl start docker 
sudo systemctl enable docker  # 부팅 시 자동 시작 
sudo systemctl status docker  # Docker 서비스 상태 확인
```

**3-7. Docker 설치 확인**
Docker가 제대로 설치되었는지 확인
```
docker --version
```

### 4. 애플리케이션 배포
**소스 코드 배포**
```
git clone https://github.com/boostcampwm2025/web30-boostcamp
cd web30-boostcamp
npm install -g pnpm
pnpm install
```
**환경설정 파일**을 서버에 복사
- `nano .env.production`
```bash
# MySQL 설정 (프로덕션)
MYSQL_ROOT_PASSWORD=your_strong_root_password
MYSQL_DATABASE=web30
MYSQL_USER=web30
MYSQL_PASSWORD=your_strong_password

# 백엔드 API 환경변수
DB_HOST=mysql
DB_PORT=3306
DB_USERNAME=web30
DB_PASSWORD=your_strong_password
DB_DATABASE=web30

# Redis 설정
REDIS_HOST=redis
REDIS_PORT=6379

# 서버 설정
PORT=3000
```

배포 서버에서 Docker를 사용하여 **애플리케이션을 실행**
```
docker-compose -f docker-compose.prod.yml up -d
```

### 5. nginx 설치
```
sudo apt install nginx nginx-common
command -v nginx
nginx -v
```

#### 프론트 빌드(dist) → nginx가 정적 파일 서빙
1) 프론트 빌드(dist) 만들기
- 결과물이 `apps/web/dist`에 생긴다.
```
cd root/web30-boostcamp
pnpm --filter ./apps/web... build
```
2) nginx가 dist를 서빙하도록 설정 (정적 서빙 + SPA + API 프록시)
- `/etc/nginx/sites-enabled/default` 수정
```nginx
server {
    listen 80;
    server_name _;

    root /var/www/port30/web;
    index index.html;

    # gzip
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css application/json application/javascript text/xml text/javascript;

    # SPA (React Router)
    location / {
        try_files $uri $uri/ /index.html;
    }

    # 정적 파일 캐싱
    location ~* \\.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 30d;
        add_header Cache-Control "public";
    }

    # API 프록시 (호스트 nginx 기준)
    location /api/ {
        proxy_pass <http://127.0.0.1:3000/>;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

```
적용:
```
sudo nginx -t
sudo systemctl reload nginx
```

3) 프론트 컨테이너 삭제
- 운영에서는 프론트 컨테이너가 필요 없으니 docker-compose에서 web 서비스를 내렸다.

4) dist를 nginx가 읽을 위치로 옮기기
- nginx 기본 권한/경로 정리용으로 `/var/www/port30/web` 같은 곳에 두는 게 좋다.
```
sudo mkdir -p /var/www/port30/web
sudo rsync -av --delete  /root/web30-boostcamp/apps/web/dist/ /var/www/port30/web/
sudo chown -R www-data:www-data /var/www/port30
```

5) 브라우저에서 `http://서버IP` 접속 시 프론트가 뜬다.

---

## CICD 적용

dev 브랜치를 기준으로 GitHub Actions를 활용한 자동 배포를 적용한다.

### 1. GitHub Secrets 설정
배포가 정상적으로 작동하려면 GitHub 저장소의 Secrets에 다음 항목을 설정해야 한다.
저장소의 **Settings > Secrets and variables > Actions** 메뉴의 **Repository secrets** 탭에서 다음 변수들을 추가

| 이름         | 설명                          | 값                                         |
| :--------- | :-------------------------- | :---------------------------------------- |
| `SSH_HOST` | 배포 서버의 공인 IP                | `223.130.160.245`                         |
| `SSH_USER` | SSH 접속 계정                   | `root`                                    |
| `SSH_KEY`  | 서버 접속용 SSH 개인키 (`id_rsa` 등) | `-----BEGIN OPENSSH PRIVATE KEY----- ...` |
> [!NOTE]
> 
> SSH_KEY
> - SSH 키 쌍(Key Pair)은 비밀번호 없이 서버에 안전하게 접속하기 위한 상호 보완적인 두 개의 파일이다.
> - 개인키(Private Key)는 보통 파일 이름이 id_rsa, id_ed25519 처럼 확장자가 없는 파일
> - cat ~/.ssh/id_rsa
> - -----BEGIN OPENSSH PRIVATE KEY-----부터 -----END OPENSSH PRIVATE KEY-----까지 전부 복사
> - `SSH_KEY`가 없는경우 생성하려면 서버 또는 로컬에서 `ssh-keygen`으로 생성한 후, 공개키(`.pub`) 내용을 서버의 `~/.ssh/authorized_keys`에 추가

### 2. 워크플로우 작동 방식
`.github/workflows/deploy-dev.yml` 파일에 설정된 파이프라인은 다음과 같이 작동한다.

1. **CI (Continuous Integration) 코드 품질 검사**
- `dev` 브랜치에 코드가 푸시되면 실행
- 의존성을 설치하고 `lint` 및 `build` 과정을 거쳐 코드의 무결성 검증
2. **CD (Continuous Deployment) SSH 기반 실서버 배포**
- CI 작업이 성공하면 실행
- SSH를 통해 NCP 서버에 접속
- 최신 코드를 `git pull` 하고, 프론트엔드를 빌드하여 Nginx 경로로 동기화
- `docker-compose.prod.yml`을 사용하여 백엔드(API, Judge)와 DB(MySQL, Redis) 서비스를 최신 상태로 갱신

### 3. 수동 배포가 필요한 경우
자동 배포가 실패하거나 수동으로 실행해야 할 때는 서버에 접속하여 다음 명령어를 순서대로 실행
```bash

cd /root/web30-boostcamp
git pull origin dev
pnpm install
pnpm --filter ./apps/web... build
sudo rsync -av --delete /root/web30-boostcamp/apps/web/dist/ /var/www/port30/web/
docker-compose -f docker-compose.prod.yml up -d --build
```
## HTTPS 적용
Certbot(Let's Encrypt)을 사용하여 NCP 서버에 HTTPS를 적용하고, 보안 연결을 강제하도록 설정하는 것을 목표로 한다.

### 1. 가비아에서 도메인 등록
http://www.tadak.site/

<img width="698" height="238" alt="image" src="https://github.com/user-attachments/assets/9afb3a07-fe40-46c7-9f1e-944aa587dfad" />


### 2. 서버 내 Certbot 설치 및 인증서 발급
- 서버에 SSH로 접속하여 다음 명령어를 실행한다.
    ```
    sudo apt update
    sudo apt install certbot python3-certbot-nginx -y
    # 인증서 발급 (도메인이 준비된 후 실행)
	sudo certbot --nginx -d tadak.site -d www.tadak.site
    ```

### 2. Nginx 설정 업데이트
- HTTPS(443 포트) 설정을 추가하고, HTTP(80 포트)로 들어오는 요청을 HTTPS로 자동 리다이렉트한다.
- apps/web/nginx.conf 및 서버의 `/etc/nginx/sites-enabled/default`를 업데이트한다.
```nginx
server {
	listen 80;
	server_name tadak.site www.tadak.site;
	#...생략
}
```

### 3. 환경 변수 업데이트
- root/.env.production.example 및 실서버의 `.env.production` 파일 내 URL 정보를 `https://`로 변경한다.
	- `VITE_API_BASE_URL=https://www.tadak.site
	- `GITHUB_CALLBACK_URL=https://www.tadak.site/api/auth/github/return`

### 4. 자동 갱신 설정
- Let's Encrypt 인증서는 90일마다 만기되므로, 자동 갱신 타이머를 확인한다.
	- `sudo systemctl status certbot.timer`
	- 만약 인증서 만료가 30일 이내로 다가오면, 별도의 명령어 입력 없이 자동으로 새 인증서를 발급받고 Nginx에 적용까지 마친다.

### 5. Certbot 재실행 및 서비스 재시작
```
sudo certbot --nginx -d tadak.site -d www.tadak.site
docker-compose -f docker-compose.prod.yml up -d --build
```
서버에서 `sudo certboot --nginx..` 명령어를 성공적으로 실행하면, 
Certbot이 서버에 있는 Nginx 설정 파일(보통 `/etc/nginx/sites-enabled/default`)을 자동으로 다음과 같이 수정한다.
- `listen 443 ssl;` 포트 추가
- SSL 인증서 경로 (`ssl_certificate`, `ssl_certificate_key`) 추가
- HTTP(80)로 들어오면 HTTPS(443)로 보내주는 `return 301 https://...` 코드 추가
- https://www.tadak.site/ 접속 성공

## 비밀번호 없이 SSH 원격 접속하기 (PEM Key 생성)
매번 비밀번호를 입력하는 대신 .pem 키(SSH Key)를 사용하여 서버에 접속하는 방법은 훨씬 보안이 뛰어나고 편리하다.

### 1. PEM 파일 권한 설정 (필수)
SSH 키 파일은 보안상 소유자 외에 다른 사람이 읽을 수 없어야 작동한다. 터미널에서 .pem 파일이 있는 폴더로 이동하여 권한을 수정해 준다.

```
chmod 400 port30-key.pem
```

### 2. 키를 사용하여 접속하기
-i 옵션을 사용하여 키 파일 경로를 지정하면 비밀번호 없이 접속된다.

```
ssh -i port30-key.pem root@223.130.160.245
```

### 3. 더 편하게 접속하기 (ssh config 설정)
매번 키 파일 경로와 IP를 적는 대신, 별명을 사용하여 ssh tadak 만으로 접속할 수 있게 설정하는 것이 가장 추천하는 방식이다.

```
nano ~/.ssh/config
```

내용 추가
```
Host tadak
    HostName 223.130.160.245
    User root
    # PEM 파일이 현재 Downloads 폴더에 있다면 아래처럼 작성
    IdentityFile ~/Downloads/port30-key.pem
```

저장 후 접속: 이제 터미널 어디서든 아래 짧은 명령어로 접속이 가능하다.

```
ssh tadak
```

<img width="682" height="744" alt="image" src="https://github.com/user-attachments/assets/b288185f-e9ee-4eeb-9ea3-e2b541ce3f43" />
