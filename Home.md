# 🎮 TADAK

<p align="center">
<img src="https://github.com/user-attachments/assets/1e97a5ca-c2d5-48b7-a919-1b0c0acfca7b" alt="TadakLogoGif" width="600">
</p>

<p align="center">
<b>타닥타닥 키보드 소리와 함께, 실시간 1:1 알고리즘 배틀 플랫폼</b>
</p>

<p align="center">
<a href="https://www.tadak.site">🌐 서비스 바로가기</a>
</p>

---

## 📍 기획 배경

혼자서 알고리즘 문제를 풀다 보면 지루하고 동기부여가 떨어지곤 합니다.
스터디를 만들어도 각자 풀고 끝나는 경우가 많고, 꾸준히 하기가 어렵습니다.

> "누군가와 함께 실시간으로 풀면 더 재밌지 않을까?"

**TADAK**은 알고리즘 문제 풀이를 **실시간 경쟁 게임**으로 재해석했습니다.
상대방의 진행 상황을 실시간으로 보며 긴장감 있게 코딩하고, 승패에 따라 레이팅이 변동됩니다.
마치 **E-Sports처럼 코딩을 즐길 수 있는 경험**을 제공합니다.

---

## 🎯 주요 기능

### 레이팅 기반 매칭
> Glicko2 레이팅 시스템을 적용하여 비슷한 실력의 상대와 공정하게 매칭됩니다.
> 대기 시간이 길어지면 매칭 범위가 자동으로 확대되어 빠르게 상대를 찾을 수 있습니다.

<img width="800" alt="레이팅 기반 매칭" src="rating-matching.png" />

### 실시간 1:1 배틀
> 같은 문제를 상대방과 동시에 풀며 경쟁합니다.
> 상대방의 테스트케이스 통과 현황을 실시간으로 확인할 수 있어 긴장감 있는 대결이 가능합니다.

<img width="800" alt="실시간 1:1 배틀" src="realtime-battle.png" />

### 관전 & 채팅
> 진행 중인 배틀을 실시간으로 관전할 수 있습니다.
> 두 플레이어의 코드와 진행률을 보며 관전자들끼리 채팅으로 소통할 수 있습니다.

<img src="https://github.com/user-attachments/assets/c64f843d-e49f-4f30-a0a6-4f3f716cd5e2" alt="관전 모드" />

### 티어 & 전적 시스템
> 브론즈부터 마스터까지, 승패에 따라 레이팅이 변동되고 티어가 결정됩니다.
> 마이페이지에서 자신의 전적과 과거 풀이 기록을 확인할 수 있습니다.

<img width="800" alt="티어 및 전적 시스템" src="tier-record.png" />

---

## 🛠 기술 스택

| 분류             | 기술 (Stack)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| :--------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Frontend**     | ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwind-css&logoColor=white) ![Zustand](https://img.shields.io/badge/Zustand-443E38?logo=zustand&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socket.io&logoColor=white) |
| **Backend**      | ![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![TypeORM](https://img.shields.io/badge/TypeORM-FE0853?style=flat&logoColor=white) ![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?logo=socket.io&logoColor=white) ![BullMQ](https://img.shields.io/badge/BullMQ-131417?style=flat&logoColor=white)                                                                                                |
| **Database**     | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)                                                                                                                                                                                                                                                                                                                                                                                 |
| **Infra/DevOps** | ![NCP](https://img.shields.io/badge/NCP_Cloud-03C75A?logo=naver&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white)                                                                                                                                                                                           |
| **External API** | ![GitHub](https://img.shields.io/badge/GitHub_OAuth-181717?logo=github&logoColor=white)                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

---

## 👥 팀 소개

> PORT 30! "항구처럼 목표에 확실하게 정박하자"

포트 30은 항상 소통에 열려 있으며, 목표를 향해 단단히 닻을 내리는 팀입니다.

| [김다연](https://github.com/dyeon-dev) | [김채영](https://github.com/cchaeyoung) | [이준섭](https://github.com/SubJeeLee) | [최효진](https://github.com/eeekeee) |
|:---:|:---:|:---:|:---:|
| <img src="https://avatars.githubusercontent.com/u/93921784?v=4" width="130" height="130"> | <img src="https://avatars.githubusercontent.com/u/123921311?v=4" width="130" height="130"> | <img src="https://avatars.githubusercontent.com/u/176148148?v=4" width="130" height="130"> | <img src="https://avatars.githubusercontent.com/u/144501864?v=4" width="130" height="130"> |

---
