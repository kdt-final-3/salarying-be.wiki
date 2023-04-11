## Main
본 페이지는 프로젝트 3주차부터 시작된 본격적 개발기간 중 사용 및 발생한 기술, 이슈에 대해 기술하고 있습니다

## Table of Contents
1. [Redis](#Redis)
2. [CORS](#CORS)
3. [JWT Token](#JWT-Token)
4. [Mail Sender](#Mail-Sender)
5. [Https Redirect](#Https-Redirect)
6. [Custom Exception](#Custom-Exception)


## Redis


## CORS
- (@CrossOrigin)Annotation 방식 & SecurityFilter 방식 모두준비
  - WebConfig : Annotation 방식 환경설정
  - SecurityConfig.CorsConfigurationSource : SecurityFilter 방식 환경설정
  - 세부적인 보안설정에 어려움이 있어 모든 Origin 요청 & 주요 메소드에 대해 모두 허용으로 설정
- 메인으로 필터방식 사용, 이슈발생시 Annotation 방식으로 우회계획
- Front 테스트 시 Filter방식에서 별다른 이슈발생X
- [해결방식 참조 프로젝트 : CardMonkey](https://github.com/card-monkey/card-monkey-BE)


## JWT Token
* **발급과정 : JwtManager/generate*Token**
    * JWT 인증과정에 필요한 사전값들을 설정하여 JWT Properties 파일구성
      * 보안을 위해 해당값은 내부에서만 공유되는 appliation-jwt.properties 값에서 추출
    * 저장해야될 정보(사용자 식별정보/Role/만료일)를 담아 claims 생성
    * Secret-Key를 Byte값으로 변환 뒤, 암호화 알고리즘과 함께 Token 적용
    * `Access & Refresh 두가지 종류발급`
      * Front로는 Access 토큰정보 전달
      * 검증 및 유효기간 연장기능을 위해 Redis에 refresh 토큰정보 저장

* **검증과정 : JwtFilter & JwtManager/getMemberInfoOf**
    * Filter단에서 Front로 부터 전달받은 Request Header의 Authorization 부분값 추출
    * `검증 1단계`
      * 지정된 Token타입(Bearer)이 맞는지 & 비어있지는 않는지 확인
    * `검증 2단계`
      * Redis에 저장된 만료토큰과 겹치지 않는지
      * 만료되거나 지원하지않는 방식의 토큰인지
      * 유저 식별정보가 있는지(claims)
    * `검증 3단계`
      * 저장된 유저 식별정보로 사용자 검색이 되는지

* **Return과정 : JwtFilter**
    * 추출된 사용자 정보, 검증에 사용된 Access정보, 인증정보를 담아 Authentication 객체생성
    * 생성된 객체는 controller단에서 인자값으로 받아 사용가능

* **발생이슈 & 극복사례**
    * `Authentication 객체관련`
        * Component Annotaion를 빠뜨려서 발생
        * Annotation 추가로 극복
    * `Filter 관련`
        * Service 단에서 Exception 발생시
        * Error 위치가 JwtFilter 부분으로 출력
        * 오류라기보다는 Filter 구조상 발생되는 문제로 추측


## Mail Sender


## Https Redirect
* **Ngnix & Let's Encrypt 활용방식**
    * 이전 프로젝트 진행 시, 사용
      * [Ngnix 설치참조](https://t-okk.tistory.com/154)
      * [Let's Encrypt 인증서발급 참조](https://nginxstore.com/blog/nginx/lets-encrypt-인증서로-nginx-ssl-설정하기/)
    * SSL 발급과정에서 제대로 발급 및 적용이 안되는 이슈발생
    * 이에 다른 방식으로 Https Redirect 적용

* **ALB 및 ACM 활용방식**
    * 구매한 Domain을 ACM(AWS Certificate Manager)을 통해 SSL 인증서 발급
    * `ALB 활용을 위한 준비과정`
        * 호스팅영역 생성
        * SSL 인증서 레코드 등록
        * Application타입 로드밸런서 생성
        * HTTP & HTTPS 접속시 로드밸런서 액션 지정
        * 로드밸런서와 연결할 Target 그룹생성 (HTTP 프로토콜 방식으로 EC2에 접근하도록 설정)
        * EC2에 iptables를 활용하여 80포트 접근을 8080포트로 Redirect 설정
        * Target 그룹 Health Check로 연결상태 확인
        * 로드밸런서와 호스팅영역 연결
    * [AWS Https Redirect 참조자료](https://tre2man.tistory.com/266)
    * [Ubuntu Iptables 참조자료](https://velog.io/@hojin9622/Ubuntu-80번-포트에서-다른-포트로-redirect)


## Custom Exception
