<h1>
  <img src="https://avatars.githubusercontent.com/u/206313018?s=200&v=4" width="50" alt="Kinover Logo" />
  Kinover 백엔드
</h1>

> [!NOTE]
> **서비스 종료 · 기록 보관용 저장소**  
> Kinover는 현재 서비스가 종료되어 운영 서버와 API 문서(Swagger)에 더 이상 접속할 수 없습니다. 이 저장소는 개발 기록 보관을 위해 공개 상태로 유지합니다.

**Kinover**는 가족만을 위한 비공개 SNS 서비스입니다.  
이 저장소는 Kinover 앱의 백엔드 서버 코드이며, Spring Boot 기반으로 구축되었습니다.

<br/>

<p align="center">
  <img src="https://raw.githubusercontent.com/Kinover/kinover_frontend/main/docs/screenshots/banner.png" width="640" alt="Kinover" />
</p>

## 화면 미리보기

<table>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/Kinover/kinover_frontend/main/docs/screenshots/01-home.png" width="160" alt="홈" /><br/><sub>홈</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Kinover/kinover_frontend/main/docs/screenshots/02-emotion.png" width="160" alt="기분 공유" /><br/><sub>기분 공유</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Kinover/kinover_frontend/main/docs/screenshots/03-calendar.png" width="160" alt="가족 일정" /><br/><sub>가족 일정</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Kinover/kinover_frontend/main/docs/screenshots/04-memory.png" width="160" alt="추억" /><br/><sub>추억</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/Kinover/kinover_frontend/main/docs/screenshots/05-ai-kino.png" width="160" alt="AI 키노" /><br/><sub>AI 키노</sub></td>
  </tr>
</table>

<br/>

## 주요 기술 스택

- **Java 17**
- **Spring Boot 3.4.2**
- **Spring Data JPA / Hibernate**
- **MariaDB**
- **Spring Security + JWT** (JJWT, java-jwt)
- **소셜 로그인**: 카카오, Apple
- **Firebase Admin SDK** (전화번호 인증용 Firebase idToken 검증)
- **WebSocket**
- **Redis Pub/Sub** (Spring Data Redis, Redisson)
- **AWS S3** (Presigned URL 기반 업로드)
- **FCM** (Firebase Cloud Messaging)
- **Swagger/OpenAPI** (springdoc-openapi)
- **MapStruct**
- **Lombok**
- **GitHub Actions** (CI/CD)
- **Amazon EC2 + Nginx + Certbot** (HTTPS 배포 환경)

<br/>

## 주요 기능

- 가족 단위 사용자/권한 시스템
- 카카오·Apple 로그인 및 JWT 기반 API 인증
- 전화번호 인증 (클라이언트 Firebase Phone Auth → 서버 idToken 검증, 중복 번호 처리)
- 가족 채팅방 및 메시지 관리
- 실시간 채팅 (WebSocket + Redis Pub/Sub)
- 가족 일정 등록/수정/조회
- 이미지 업로드 (S3 + Presigned URL)
- FCM 푸시 알림
- 추억(Memory) 및 댓글 관리
- 챌린지/추천 챌린지 관리
- OpenAI 기반 AI 대화 API 연동
- Swagger UI API 문서 제공 (`/swagger-ui/index.html`, 서비스 종료로 현재 비공개)

<br/>

## 배포 환경

- Ubuntu 22.04 on Amazon EC2
- Nginx 리버스 프록시 및 HTTPS 적용
- GitHub Actions 기반 빌드/배포 자동화
- 배포 방식: JAR 산출물 + `.env` 전달 후 원격 재기동

<br/>

## 실행 방법

```bash
./gradlew clean build
nohup java -Duser.timezone=Asia/Seoul -jar build/libs/kinover_backend-0.0.1-SNAPSHOT.jar > nohup.out 2>&1 &
```

<br/>

## 관련 저장소

- 프론트엔드: [Kinover/kinover_frontend](https://github.com/Kinover/kinover_frontend)
- 아키텍처 문서: [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md)
