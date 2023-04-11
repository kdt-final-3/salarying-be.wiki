## Main
본 페이지는 프로젝트 3주차부터 시작된 본격적 개발기간 중 사용 및 발생한 기술, 이슈에 대해 기술하고 있습니다

## Table of Contents
1. [Redis](#Redis)
2. [CORS](#CORS)
3. [JWT Token](#JWT-Token)
4. [Mail Sender](#Mail-Sender)
5. [Https Redirect](#Https-Redirect)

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
    * ALB 활용을 위한 준비과정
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
