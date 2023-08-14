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

- 로그인 구현   
    
    ![화면 캡처 2023-08-14 200832](https://github.com/potato-club/dessert-gallery-back/assets/84797433/6913c9f6-f124-405a-8a61-b1e5f415226f)

- 메인 페이지

    ![메인페이지](https://github.com/potato-club/dessert-gallery-back/assets/84797433/6be20da2-4be6-4011-b32d-f2a05b855636)

- 공지 게시판

    ![공지 게시판](https://github.com/potato-club/dessert-gallery-back/assets/84797433/e473dde4-63de-444c-996d-f0c58e63f97a)

- 가게 게시글

    ![가게 게시글](https://github.com/potato-club/dessert-gallery-back/assets/84797433/edae59f7-6cd1-4980-ae04-2cf960d81ae3)

- 게시글 상세보기

    ![게시글 상세보기](https://github.com/potato-club/dessert-gallery-back/assets/84797433/ee991146-8f3d-4260-9792-d2f2bdff4e0e)

- 캘린더

    ![캘린더 관리](https://github.com/potato-club/dessert-gallery-back/assets/84797433/70438326-9208-4ca0-b647-da361bdb6c4a)

- 후기글

    ![후기글](https://github.com/potato-club/dessert-gallery-back/assets/84797433/28ce6479-7e1d-483a-a1ce-c1ce63937c20)

    ![후기 작성](https://github.com/potato-club/dessert-gallery-back/assets/84797433/c715d1ee-d4de-4ed0-868c-7669db929175)

- 마이페이지 : 내 프로필 설정

    ![마이페이지](https://github.com/potato-club/dessert-gallery-back/assets/84797433/0edb883a-e21a-4d34-97ae-e5b127e16f94)

- 마이페이지 : 팔로우 관리

    ![팔로우](https://github.com/potato-club/dessert-gallery-back/assets/84797433/f2af2619-6dc0-4e8e-9250-1011792e6356)

- 마이페이지 : 1대1 채팅

    ![1대1 채팅](https://github.com/potato-club/dessert-gallery-back/assets/84797433/82f4f884-ccde-42ba-9fe5-8741aa8b8f51)

- 마이페이지 : 북마크

     ![북마크](https://github.com/potato-club/dessert-gallery-back/assets/84797433/8f16c5c8-0230-41fc-b96a-a886e23674be)

- 마이페이지 : 내가 쓴 글

    ![내가 쓴 글](https://github.com/potato-club/dessert-gallery-back/assets/84797433/725af2ac-eba7-4dc2-ac57-83a670563f5e)

- 카카오 맵

    ![카카오맵](https://github.com/potato-club/dessert-gallery-back/assets/84797433/e5af4672-4d9c-48a1-bed9-b7aa4b32c4cd)

<br/>

## 💫 개발 경험에 대한 평가

