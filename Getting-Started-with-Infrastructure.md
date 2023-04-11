## Main

본 페이지는, 프로젝트 시작 1주일간의 진행내용을 담고 있으며
기획 및 설계 기간이였기에, 인프라 구성 위주로 진행되었습니다

## Table of Contents
1. [AWS EC2 Ubuntu Server](#AWS-EC2-Ubuntu-Server)
2. [MYSQL Database](#MYSQL-Database)
3. [GitHub Action CI/CD](#GitHub-Action-CI/CD)

## AWS EC2 Ubuntu Server

* **Server Spec**
    - t2.micro ( 1GB RAM / 30GB 저장소 )
    - Linux ( Ubuntu 20.04 LTS )
    - Custom 보안그룹 적용 ( HTTP/HTTPS/SSH ) 
    - ALB(AWS LoadBanlancer) 사용을 위해 Elastic IP 적용

* **구축과정**
    - [SSH를 활용한 서버연결 구축 : MacOS iTerm 기준](https://jy-tblog.tistory.com/32)
    - SpringBoot Service 구축을 위해 openjdk 11.0.18 설치

## MYSQL Database
* **AWS RDS**
    - RDBMS : MYSQL 구축 (요청버젼인 8.0.29)
    - [RDS 생성 후 EC2와 연동](https://bcp0109.tistory.com/357)
    - 구축 1주일만에 Free tier 소진이슈 발생 : 보안수준이 낮은 ID/PW 와 관련이 있을것으로 추측

* **NAS Docker**
    - 가정에서 운영중인 NAS 서버에 Docker를 활용하여 MYSQL 구축
    - [Docker 다운로드 & 설치](https://www.lainyzine.com/ko/article/how-to-install-and-use-docker-on-your-synology-nas/)
    - [MYSQL 환경설정 및 경로설정 1](https://blog.dalso.org/article/xpenology-docker-mariadb-install)
    - [MYSQL 환경설정 및 경로설정 2](https://blogger.pe.kr/969)
    - [MYSQL 초기설정 : 권한부여](https://java119.tistory.com/61)
    - [Docker 관련 공유권한 설정](https://euhyeji.blogspot.com/2019/05/synology-nas-docker.html)
    - 실사용 DB 및 테스트용 DB 생성 후, 접속정보 내부배포

## GitHub Action CI/CD
