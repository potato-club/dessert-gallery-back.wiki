# 디저트 갤러리

## 📖 프로젝트 개요 및 구조 설명

### 프로젝트 개요
- 수제 케이크나 맞춤형 디저트를 주문하려면 직접 인스타 등을 통한 예약을 해야 하는 것이 불편하여 개발하게 됨.
- 손님이 원하는 키워드로 가게들을 검색해 정보를 찾아볼 수 있는 웹사이트를 구상함.
- 손님들은 가게 메뉴들을 살펴보며 주문하고 싶은 것이 있으면 팔로우 후 1대1 채팅을 통해 주문함. 

### 프로젝트 구성도
> 

<h2>기술 스택 및 구성도</h2>

<br/>

> - Spring Framework
>    - Spring Boot - 스프링 기반 프레임워크
> - Amazon Linux 2 + Nginx - 서버 컴퓨터 환경
> - MySQL - 기본 데이터베이스
> - AWS RDS - 클라우드 데이터베이스
> - Spring Data JPA + QueryDsl - Type ORM 기술
> - Docker - 배포를 위한 컨테이너 가상화
> - Jenkins ( CI / CD ) - 자동화 배포
> - Swagger (Springdoc) 

<br/>

- **각 서비스 역할**
>   - `Chat Service` 
>       - 1
>
>   - `Mail Service` 
>       - 2
>
>   - `KakaoMap Service` 
>       - 3
>
>   - `Follow Service` 
>       - 4
>
>   - `User Service` 
>       - 5
>
>   - `Store Service`
>       - Store Service
>           - 6
>       - StoreBoard Service
>           - 7
>       - StoreList Service
>           - 8
>       - NoticeBoard Service
>           - 9
>
>   - `Review Service` 
>       - 10
>
>   - `AWS S3 Service` 
>       - 11

<br/>

## 🪄 서비스 핵심 기능 요약
### Screen UI

- 로그인 구현 (User Service)   
    
    ![화면 캡처 2023-08-14 200832](https://github.com/potato-club/dessert-gallery-back/assets/84797433/6913c9f6-f124-405a-8a61-b1e5f415226f)



<br/>

## 💫 개발 경험에 대한 평가

