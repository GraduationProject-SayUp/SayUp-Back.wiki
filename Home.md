# SayUp Backend Repository

<br>

### 프로젝트 디렉토리 구조

```
src/
└── main/
    └── java/
        └── com.sayup.SayUp/
            ├── aop/                # 공통 관심사 처리
            ├── config/             # 전역 설정 (보안, Swagger 등)
            ├── controller/         # REST API 엔드포인트
            ├── dto/                # 요청/응답 DTO
            ├── entity/             # JPA 엔티티
            ├── kakao/              # 카카오 로그인 모듈
            ├── repository/         # JPA Repository
            ├── security/           # 인증/인가 구성
            └── service/            # 비즈니스 로직 처리
```

<br>

### 기술 스택

<p align="left">
  <img src="https://img.shields.io/badge/Java-17-007396?style=for-the-badge&logo=OpenJDK&logoColor=white" alt="Java"/>
  <img src="https://img.shields.io/badge/Gradle-7.x-02303A?style=for-the-badge&logo=Gradle&logoColor=white" alt="Gradle"/>
  <img src="https://img.shields.io/badge/Spring%20Boot-3.4.0-6DB33F?style=for-the-badge&logo=Spring&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/JPA%2FHibernate-59666C?style=for-the-badge&logo=Hibernate&logoColor=white" alt="JPA"/>
  <img src="https://img.shields.io/badge/Spring%20Security-JWT-34495E?style=for-the-badge&logo=Spring%20Security&logoColor=white" alt="Security"/>
</p>
<p align="left">
  <img src="https://img.shields.io/badge/Docker-Container-2496ED?style=for-the-badge&logo=Docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=for-the-badge&logo=GitHub%20Actions&logoColor=white" alt="GitHub Actions"/>
  <img src="https://img.shields.io/badge/OpenAI-GPT-412991?style=for-the-badge&logo=OpenAI&logoColor=white" alt="OpenAI"/>
  <img src="https://img.shields.io/badge/Kakao-Login-FFCD00?style=for-the-badge&logo=KakaoTalk&logoColor=000000" alt="Kakao Login"/>
</p>

<br>

### Docker 기반 CI/CD 설정

GitHub Actions를 활용해 Docker 이미지를 빌드하고 Docker Hub로 자동 배포합니다.

#### Workflow: `.github/workflows/docker.yaml`

* `main` 브랜치에 push 시 자동 실행
* JDK 17 환경에서 Gradle 빌드
* Docker Buildx로 이미지 생성 및 태깅
* 다음 형식으로 Docker Hub에 업로드

  * `sayup:latest`
  * `sayup:<commit-hash>`
  * `sayup:<gradle-version>`

* `build-args`를 활용한 환경 변수 주입

**GitHub Secrets**

* `DB_PASSWORD`
* `ChatGptAPI`
* `DOCKERHUB_TOKEN`
* `DOCKERHUB_USERNAME`
