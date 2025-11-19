# OAuthPoC

OAuthPoC는 산학캡스톤 프로젝트에서 제가 맡고 있는 `accountService`의 OAuth 로그인 기능을 검증하기 위한 Spring Boot 기반 PoC 프로젝트입니다.
Google, Kakao, Naver 3개 플랫폼의 OAuth 인증을 지원하며, Google의 경우 추가로 Google People API를 호출하여 사용자 프로필 정보를 불러옵니다.

## 주요 기능 및 검증 목표

- **Google, Kakao, Naver OAuth 로그인 지원**
- Google 로그인 시, People API를 통해 생일, 성별 등 추가 정보 조회
- 각 플랫폼별 사용자 정보 평탄화 및 일관된 파싱 방식 적용
- 인증 성공 후 사용자 프로필을 백엔드에 전달, JSON 형태로 표시

## 프로젝트 구조

```
src/
  main/
    java/dartoo/oauthpoc/
      CustomOAuth2UserService.java  // OAuth 사용자 정보 커스텀 처리
      OAuthPoCApplication.java      
      SecurityConfig.java           // Spring Security 설정
      TestController.java           // 테스트용 API 컨트롤러
    resources/
      application.yml               // OAuth 및 API 설정
      static/index.html             // 결과 확인용 매우 간단한 프론트엔드
```

## 인증 흐름

1. 사용자가 Google, Kakao, Naver 중 하나로 로그인 시도
2. Spring Security가 각 플랫폼의 OAuth2 인증 절차 수행
3. `CustomOAuth2UserService`에서 플랫폼별 사용자 정보 파싱
    - Google: 기본 프로필 + People API 호출로 생일/성별 추가
    - Naver: 응답 내 `response` 필드만 추출하여 평탄화
    - Kakao: 기본 응답 구조 사용
4. 파싱된 사용자 정보가 백엔드에 전달되어 활용 가능

## Google People API 활용

- 기본 Google OAuth 프로필에는 생일, 성별 정보가 포함되지 않음
- 추가적으로 People API를 호출하여 `birthdays`, `genders` 필드 획득
- `application.yml`에 필요한 scope(`user.birthday.read` 등) 추가 필요

## 참고

- 본 프로젝트는 PoC 용도로, 실서비스 적용 전 추가적인 보안 및 예외처리 필요
- Google People API 사용 시, Google Cloud Console에서 API 활성화 및 scope 동의 필요