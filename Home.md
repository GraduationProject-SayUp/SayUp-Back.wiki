<html>
<body>

<!--StartFragment--><html><head></head><body><h1>🧾 SayUp 백엔드 프로젝트 구조</h1>

<blockquote>
<p>이 문서는 <code inline="">SayUp-Back</code> 프로젝트의 백엔드 구조와 핵심 서비스들의 역할을 설명하는 개발자용 문서입니다. 구조적 이해와 유지보수를 목적으로 작성되었습니다.</p>
</blockquote>

<br>

<h2>🗂️ 전체 구조</h2>
<pre><code>src/
└── main/
    └── java/
        └── com.sayup.SayUp/
            ├── aop/
            ├── config/
            ├── controller/
            ├── dto/
            ├── entity/
            ├── kakao/
            ├── repository/
            ├── security/
            └── service/
</code></pre>

<br>

<h2>🐳 Docker CI/CD 설정</h2>

<p>GitHub Actions를 통한 자동화된 Docker 이미지 빌드 및 Docker Hub 배포를 지원합니다.</p>

**🔧 주요 Workflow 내용 (<code>.github/workflows/docker.yml</code>)**

<ul>
  <li><strong>main</strong> 브랜치에 <code>push</code> 또는 <code>pull request</code> 발생 시 실행</li>
  <li>JDK 17 설정 및 Gradle 빌드</li>
  <li>Docker Hub 로그인 후 Buildx 설정</li>
  <li>다음과 같은 태그로 이미지 푸시:
    <ul>
      <li><code>sayup:latest</code></li>
      <li><code>sayup:&lt;commit-hash&gt;</code></li>
      <li><code>sayup:&lt;gradle-version&gt;</code></li>
    </ul>
  </li>
  <li>Gradle <code>build-args</code>를 통해 환경 변수 주입 지원</li>
</ul>

<p>📄 <strong>환경 변수:</strong> <code>DB_PASSWORD</code>, <code>ChatGptAPI</code>, <code>DOCKERHUB_TOKEN</code>, <code>DOCKERHUB_USERNAME</code>은 <strong>GitHub Secrets</strong>에 등록 필요</p>

<br>

<h2>📦 패키지별 설명</h2>

<h3>🔁 <code inline="">aop/</code></h3>
<ul>
<li>
<p><code inline="">Logging</code>:<br>
모든 API 요청/응답 로그를 처리하는 AOP (Aspect-Oriented Programming) 설정<br>
로깅 필터, 시간 측정 등 공통 관심사 분리</p>
</li>
</ul>

<br>

<h3>⚙️ <code inline="">config/</code></h3>
<ul>
<li>
<p><code inline="">AppConfig</code>, <code inline="">AsyncConfig</code>, <code inline="">SecurityConfig</code>, <code inline="">SwaggerConfig</code>:<br>
전역 설정 모음<br>
비동기 처리, 보안 필터, Swagger API 문서 설정 등을 담당</p>
</li>
</ul>

<br>

<h3>🎮 <code inline="">controller/</code></h3>
<blockquote>
<p>사용자 요청이 처음 들어오는 레이어 (REST API Entry Point)</p>
</blockquote>
<ul>
<li>
<p><code inline="">AuthController</code>: 사용자 인증 및 토큰 발급</p>
</li>
<li>
<p><code inline="">UserController</code>: 사용자 정보 조회/수정</p>
</li>
<li>
<p><code inline="">OpenaiController</code>: OpenAI ChatGPT 관련 요청 처리</p>
</li>
<li>
<p><code inline="">UserAudioUploadController</code> 오디오 업로드</p>
</li>
<li>
<p><code inline="">UserTTSVectorController</code> 텍스트 → 음성 벡터 변환</p>
</li>
<li>
<p><code inline="">UserVoiceConversionController</code> 목소리 변조 기능</p>
</li>
<li>
<p><code inline="">FriendshipController</code> 친구 요청 및 수락</p>
</li>
</ul>

<br>

<h3>📩 <code inline="">dto/</code></h3>
<blockquote>
<p>계층 간 데이터 전달 객체들 (Request / Response 모델)</p>
</blockquote>
<ul>
<li>
<p><code inline="">AuthRequestDTO</code>, <code inline="">AuthResponseDTO</code>: 인증 요청/응답</p>
</li>
<li>
<p><code inline="">UserVoiceDTO</code>, <code inline="">PendingRequestDTO</code>, <code inline="">SearchDTO</code>: 도메인별 데이터 전달용 객체</p>
</li>
</ul>

<br>

<h3>🌐 <code inline="">entity/</code></h3>
<blockquote>
<p>DB와 매핑되는 JPA 엔티티</p>
</blockquote>
<ul>
<li>
<p><code inline="">User</code>, <code inline="">UserVoice</code>, <code inline="">Friendship</code>, <code inline="">Chat</code>, <code inline="">Messages</code>, <code inline="">PendingRequest</code> 등<br>
데이터베이스 테이블에 대응되는 도메인 모델</p>
</li>
</ul>

<br>

<h3>🟡 <code inline="">kakao/</code></h3>

<blockquote>
<p>카카오 로그인 관련 기능 전용 모듈</p>
</blockquote>

<h4>📂 controller</h4>
<ul>
<li>
<p><code inline="">KakaoRedirectController</code>: 카카오 로그인 페이지로 리디렉션</p>
</li>
<li>
<p><code inline="">KakaoCallbackController</code>: 로그인 후 인가 코드 처리 &amp; JWT 발급</p>
</li>
</ul>
<h4>📂 dto</h4>
<ul>
<li>
<p><code inline="">KakaoLoginDto</code>, <code inline="">KakaoTokenResponseDto</code>, <code inline="">KakaoUserInfoResponseDto</code>: <br> 카카오 API 응답 파싱용 DTO</p>
</li>
</ul>
<h4>📂 service</h4>
<ul>
<li>
<p><code inline="">KakaoService</code>: 인가 코드 → 액세스 토큰 → 사용자 정보 흐름 처리</p>
</li>
</ul>

<br>

<h3>🗃️ <code inline="">repository/</code></h3>
<blockquote>
<p>데이터베이스 접근 (JPA 기반)</p>
</blockquote>
<ul>
<li>
<p><code inline="">UserRepository</code>, <code inline="">FriendshipRepository</code>, <code inline="">UserVoiceRepository</code>: Entity에 대한 CRUD 및 쿼리 처리</p>
</li>
</ul>

<br>

<h3>🛡️ <code inline="">security/</code></h3>
<blockquote>
<p>Spring Security 기반 인증/인가 구성</p>
</blockquote>
<ul>
<li>
<p><code inline="">JwtAuthenticationFilter</code>: JWT 인증 필터</p>
</li>
<li>
<p><code inline="">JwtTokenProvider</code>: 토큰 생성/파싱</p>
</li>
<li>
<p><code inline="">CustomUserDetails</code>: 유저 인증 객체</p>
</li>
</ul>

<br>

<h3>✨ <code inline="">service/</code></h3>
<blockquote>
<p>실제 비즈니스 로직이 구현되는 계층</p>
</blockquote>
<ul>
<li>
<p><code inline="">UserService</code>, <code inline="">AuthService</code>, <code inline="">UserVoiceService</code>, <code inline="">OpenaiService</code>, <code inline="">FriendshipService</code>: <br>
컨트롤러 요청을 처리하며, DB와의 연결 및 외부 서비스 호출 담당</p>
</li>
</ul>

<h4>🔐 <code inline="">AuthService</code></h4>
<blockquote>
<p>사용자 인증, 회원가입, JWT 발급/무효화 등을 담당합니다.</p>
</blockquote>
<p><strong>핵심 기능</strong></p>
<ul>
<li>
<p><code inline="">register(...)</code> : 이메일 중복 검사 후 신규 사용자 등록</p>
</li>
<li>
<p><code inline="">loadOrCreateUser(email)</code> : 소셜 로그인 사용자를 자동 등록</p>
</li>
<li>
<p><code inline="">login(...)</code> : 인증 매니저를 통한 로그인 및 토큰 발급</p>
</li>
<li>
<p><code inline="">invalidateToken(token)</code> : 블랙리스트에 토큰 등록</p>
</li>
<li>
<p><code inline="">isTokenBlacklisted(token)</code> : 토큰 무효화 여부 확인</p>
</li>
<li>
<p><code inline="">loadUserByUsername(...)</code> : Spring Security의 UserDetailsService 구현체</p>
</li>
</ul>

<h4>🤖 <code inline="">OpenaiService</code></h4>
<blockquote>
<p>GPT-3.5-turbo 기반으로 한국어 튜터 역할의 OpenAI API와 통신합니다.</p>
</blockquote>
<p><strong>핵심 기능</strong></p>
<ul>
<li>
<p><code inline="">getChatResponse(String userMessage)</code></p>
<ul>
<li>
<p>system prompt를 통해 튜터 역할 고정</p>
</li>
<li>
<p>GPT에 사용자 질문 전달 후 답변 추출</p>
</li>
</ul>
</li>
</ul>
<p><strong>사용 기술:</strong></p>
<ul>
<li>
<p>RestTemplate, ObjectMapper, GPT OpenAI API</p>
</li>
<li>
<p>API 호출 시 JSON 구조 파싱 및 예외 처리 포함</p>
</li>
</ul>

<h4>🔊 <code inline="">UserVoiceService</code></h4>
<blockquote>
<p>사용자 음성 파일 업로드 처리 및 Python 서버와 연동합니다.</p>
</blockquote>
<p><strong>핵심 기능</strong></p>
<ul>
<li>
<p><code inline="">uploadFile(String token, MultipartFile file)</code></p>
<ul>
<li>
<p>JWT 기반 사용자 인증</p>
</li>
<li>
<p>파일 저장 (경로는 <code inline="">uploadDir</code>)</p>
</li>
<li>
<p>DB에 <code inline="">UserVoice</code> 정보 저장</p>
</li>
<li>
<p>저장 후 Python 서버에 비동기 처리 요청</p>
</li>
</ul>
</li>
<li>
<p><code inline="">processFileAsync(...)</code></p>
<ul>
<li>
<p><code inline="">@Async</code> 를 사용한 비동기 요청</p>
</li>
<li>
<p>파일 경로와 토큰을 Python 서버로 전달</p>
</li>
</ul>
</li>
<li>
<p><code inline="">sendToPythonServer(...)</code></p>
<ul>
<li>
<p><code inline="">MultipartFormData</code> 요청 생성</p>
</li>
<li>
<p>FastAPI 서버와 통신하여 음성 처리 결과 수신</p>
</li>
</ul>
</li>
</ul>
<p><strong>사용 기술</strong></p>
<ul>
<li>
<p>RestTemplate, @Async, MultipartFile, FileSystemResource</p>
</li>
<li>
<p>사용자 연동 로직 포함 (User-UserVoice 1:1 관계 유지)</p>
</li>
</ul>

</html>