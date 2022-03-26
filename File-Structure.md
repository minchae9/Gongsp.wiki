# Front

```
├── public
│   ├── icons
│   │   ├── _paper-plane.svg
│   │   ├── _x-btn.svg
│   │   └── success-filled.svg
│   ├── images
│   │   └── login.jpg
│   └── index.html
└── src
    ├── App.js
    ├── components
    │   ├── emailConfirm.js
    │   ├── login.js
    │   └── signup.js
    ├── index.js
    ├── pages
    │   ├── Home.js
    │   ├── Meetingrooms.js
    │   ├── Profile.js
    │   ├── Schedule.js
    │   ├── Settings.js
    │   └── Studyrooms.js
    └── statics
        ├── css
        │   ├── login.css
        │   ├── login.css.map
        │   ├── main.css
        │   ├── main.css.map
        │   ├── modal.css
        │   ├── modal.css.map
        │   ├── signup.css
        │   └── signup.css.map
        └── scss
            ├── login.scss
            ├── main.scss
            ├── modal.scss
            └── signup.scss
```

# Back

```
─── main
    ├── java
    │   └── com.gongsp
    │       │   ServerApplication.java  // 메인 실행 파일
    │       ├── api                     // Backend API 구현 Class 집합
    │       │   ├── controller          // REST API 요청 컨트롤러
    │       │   ├── request             // REST API 요청 DTO
    │       │   ├── response            // REST API 응답 DTO
    │       │   └── service             // 비즈니스 로직처리 서비스
    │       ├── common                  // 공용 Class 집합
    │       │   ├── auth
    │       │   │       JwtAuthenticationFilter.java  // 인증을 위한 JWT 필터
    │       │   │       GongUserDetails.java          // 인증을 위한 UserDetails 구현체
    │       │   │       GongUserDetailService.java    // 인증을 위한 UserDateilsService 구현체
    │       │   ├── model.response      
    │       │   │       BaseResponseBody.java         // 공용 Response Body Class
    │       │   └── util
    │       │   │       JwtTokenUtil.java             // JWT 토큰 발급 및 검증 유틸
    │       │   │       ResponseBodyWriteUtil.java    // Response Body 생성 유틸
    │       ├──  config
    │       │       SecurityConfig.java               // Spring Security 설정
    │       └── db
    │           ├── entity
    │           └── repository
    └── resources
            application.properties       // Spring Application 설정 파일
```