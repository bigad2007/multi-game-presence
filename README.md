# Discord Multi-Game Rich Presence Manager

> [ 본 스크립트는 교육 및 연구 목적으로 제작되었습니다 ]  
> [ FOR EDUCATIONAL AND RESEARCH PURPOSES ONLY ]

<p align="left">
  <a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YOUTUBE-@BIGAD2007-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube"></a>
  <a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/DISCORD-COMMUNITY-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
  <img src="https://img.shields.io/badge/CREATOR-비가드%20(BIGAD)-5865F2?style=for-the-badge" alt="Creator">
</p>

---

## 📌 언어 선택 / Select Language

- [한국어 (Korean)](#-한국어-korean)
- [English](#-english)

---

## 🇰🇷 한국어 (Korean)

### 1. 개요 (Overview)
`multi-game-presence`는 백그라운드에서 실행 중인 다중 게임 프로세스를 실시간으로 감지하여, 디스코드 프로필의 활동 상태(Rich Presence)를 우선순위에 따라 지능적으로 자동 전환 및 표시해 주는 도구입니다. 복잡한 수동 변경 없이 실행 중인 주요 게임 상태를 프로필에 즉각 반영합니다.

### 2. 공식 커뮤니티 & 유튜브 채널 (Official Links)
* 📺 **공식 유튜브**: [비가드 (@Bigad2007)](https://www.youtube.com/@Bigad2007)
* 💬 **공식 디스코드**: [비가드 커뮤니티 참가하기](https://discord.gg/bE5fAxyNWj)
* 깃허브 외 더 많은 스크립트와 도구들은 공식 디스코드에서 제공됩니다.

### 3. 브라우저 콘솔 오류 해결 (Allow Pasting 해결법)
개발자 도구(F12) 콘솔 창에 코드 붙여넣기 시도시 경고가 뜨며 차단되는 경우:
1. 브라우저 콘솔 입력창에 아래 명령어를 입력하고 `Enter`를 누릅니다:
   ```bash
   allow pasting
   ```
   *(한국어 브라우저 환경인 경우: `붙여넣기 허용`)*
2. 경고가 해제되면 코드를 다시 붙여넣고 실행합니다.
> **참고**: 이는 Chromium 계열 브라우저의 정상적인 Self-XSS 보안 방어 동작입니다.

### 4. 주요 기능 (Key Features)
* **다중 게임 프로세스 실시간 스캔**: 복수의 게임 실행 시 우선순위(Priority) 룰셋에 따라 프로필 자동 전환
* **커스텀 Rich Presence 자산 매핑**: 세부 활동 문구(Details), 현재 상태(State), 대형/소형 이미지 및 바로가기 버튼 커스터마이징
* **리소스 최적화**: 무한 루프 부하를 최소화한 저전력·경량 백그라운드 프로세스

---

# ☕ 후원하기 (Support & Donate)

> ### 🪙 **BTC (Bitcoin) 후원 지갑 주소**
> 
> # `bc1qk3y9ksxh97z7x5a9vf2tcp5376gdzhymzmrnyx`
> 
> 여러분의 후원은 지속적인 도구 업데이트, 오픈소스 개발 및 리버스 엔지니어링 연구에 큰 힘이 됩니다!  
> Your donation greatly supports ongoing maintenance, open-source projects, and technical research.

---

### 5. 저작권 및 면책 조항 (License & Disclaimer)
* 본 도구는 웹 프로토콜, IPC/RPC 통신 및 클라이언트 아키텍처 연구를 위한 **순수 교육 및 연구 목적**으로 제작되었습니다.
* 모든 코드 및 자료의 저작권은 **비가드 (Bigad)** 에게 있으며, 비인가 무단 재배포 및 2차 수정을 금합니다.

<br>

---

## 🇺🇸 English

### 1. Overview
`multi-game-presence` is an intelligent Discord Rich Presence automation tool that monitors multiple running game processes in real time and dynamically updates your profile status based on custom priority rules.

### 2. Official Links
* 📺 **YouTube**: [Bigad Official Channel (@Bigad2007)](https://www.youtube.com/@Bigad2007)
* 💬 **Discord**: [Join Official Discord Server](https://discord.gg/bE5fAxyNWj)

### 3. Browser Console Warning (`allow pasting`)
If the browser console blocks your paste action with a Self-XSS warning:
1. Type the following command into the console and press `Enter`:
   ```bash
   allow pasting
   ```
2. Once verified, paste the script again and execute.
> **Note**: This is standard browser security behavior designed to prevent unauthorized console injection.

### 4. Key Features
* **Multi-Process Detection**: Automatically switches display priorities when multiple target games are active.
* **Full RPC Customization**: Easily configure status text, timestamps, custom asset icons, and interaction buttons.
* **Resource Efficient**: Lightweight background architecture with minimal CPU/RAM footprint.

---

# ☕ Support & Donation

> ### 🪙 **BTC (Bitcoin) Wallet Address**
> 
> # `bc1qk3y9ksxh97z7x5a9vf2tcp5376gdzhymzmrnyx`
> 
> Supporting open-source research and continuous development is always appreciated!

---

### 5. Copyright & Legal Disclaimer
* This project is developed **strictly for educational and research purposes**.
* Copyright (c) 2026 **Bigad (비가드)**. All rights reserved. Unauthorized redistribution or commercial use is strictly prohibited.
