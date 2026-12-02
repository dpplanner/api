# DPlanner API

> 동아리 공간 · 물품 예약 스케줄러 DPlanner의 백엔드

![배너](docs/banner.png)

[![Java](https://img.shields.io/badge/Java-17-orange)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.1.2-green)](https://spring.io/)

- 서비스: [웹](https://dplanner.co.kr) · [App Store](https://apps.apple.com/kr/app/dplanner/id6479958276) · [Google Play](https://play.google.com/store/apps/details?id=com.baggytsk.dplanner)
- 앱: [dpplanner/app](https://github.com/dpplanner/app)
- 가입자 305명 (탈퇴 제외) · 클럽 41개 · 최근 30일 예약 요청 293건 — 2026.10.06 기준

---

<br>

## 💡 소개

동아리를 만들고 초대 코드로 멤버를 모은 뒤, 연습실 · 물품 같은 공유 자원을 시간표에서 예약하는 서비스입니다.

관리자는 예약을 승인 · 거절하고, 회원은 사용이 끝나면 반납 사진을 남길 수 있습니다.

<br>

## 🌟 주요 기능

| 도메인 | 기능 |
|---|---|
| 회원 | 소셜 로그인 (애플 · 구글 · 카카오 · 네이버), 탈퇴 |
| 클럽 | 생성, 초대 코드 가입, 역할 · 권한 관리 |
| 예약 | 공유 자원 시간표 예약, 관리자 승인 · 거절, 반납, 예약 잠금(락) |
| 커뮤니티 | 게시판 · 댓글, 신고 · 차단 |
| 알림 | FCM 푸시, 알림 메시지 |

<br>

## 🛠 Tech Stack

| 구분 | 기술 |
|---|---|
| Language · Framework | Java 17, Spring Boot 3.1.2 |
| Data | Spring Data JPA, Oracle Autonomous DB, Redis |
| Auth | Spring Security, JWT, 소셜 로그인 토큰 서버 검증 |
| Infra | Oracle Cloud E2.1.Micro (Docker, nginx), AWS S3, Firebase Cloud Messaging |
| CI/CD · Monitoring | GitHub Actions, Docker buildx, Sentry, UptimeRobot, Actuator |

<br>

## 🏗 아키텍처

![아키텍처](docs/architecture.png)

![ERD](docs/erd.png)

- 권한은 역할(`ADMIN · MANAGER · USER`)과 클럽별 권한 묶음(`ClubAuthority`)으로 나누고, 서비스 메서드의 `@RequiredAuthority` AOP에서 검사합니다

<br>

## ☁️ 배포

- 태그 push → GitHub Actions가 이미지 빌드 → 서버에서 컨테이너 교체 및 헬스체크
- 1GB 무료 서버라 컨테이너 하나만 띄우고 있습니다. 배포 중 약 2분 중단 (블루/그린 무중단 배포에서 변경, 2026.09부터)

<br>

## 🗓 이력

| 시기 | 내용 |
|---|---|
| 2023.07~2024.07 | 백엔드 개발, iOS · Android v1.0.0 출시 |
| 2026.06 | 서버 운영 재개: 모니터링, 태그 자동 배포, 서버 · DB 이전, 웹 지원 ([#62](https://github.com/dpplanner/api/pull/62)~[#71](https://github.com/dpplanner/api/pull/71)) |
| 2026.09 | 1GB 무료 서버로 이전, 단일 컨테이너 배포 |
| 2026.10~12 | 소셜 토큰 서버 검증 · 옛 로그인 차단, 탈퇴 30일 뒤 익명화, DB 연결 끊김 대응 ([#72](https://github.com/dpplanner/api/pull/72)~[#75](https://github.com/dpplanner/api/pull/75)) |

<br>

## 👥 팀

| GitHub | 역할 |
|---|---|
| [@chanyoung1998](https://github.com/chanyoung1998) | Backend |
| [@iimpala](https://github.com/iimpala) | Backend, 앱 출시 |
| [@J2in](https://github.com/J2in) | Frontend, 디자인 |
| [@baggytsk](https://github.com/baggytsk) | Frontend, 2026.05~ 서버 운영 |
