Welcome to the jeommechu_back wiki!

# 목표
최소 기능만 갖춰서 최대한 빠르게 배포한다

# 기능
* 로그인, 로그아웃, 탈퇴
  * 카카오
  * 마이 페이지
    * 로그아웃
    * 탈퇴
* 한/중/양 메뉴 추천
  * 챗지피티한테 물어봄
  * 사진?
  * 랜덤으로 추천 (n개)

# 요구사항
* 문서
  * **원페이저 -> 조영용**
  * **ERD -> 지연씨**
  * **화면설계 (피그마?) -> 초안만 세연씨가**
  * API 명세 (RESTDocs) -> 일단 문서로 하고, 그 뒤에 작업
  * 컨벤션
    * front - eslint
    * back - ktlint(?)
* 서버
  * AWS, EC2, 영용이가 비용 냄
  * EC2 안에 DB까지 설치 (mariadb)

# 기술 스택
* css framework
  * tailwind
* front
  * vite - 빌드 도구?
  * react (CSR)
* back
  * gradle
  * kotlin (최신)
  * 스프링 부트 (최신)
* db
  * 마리아
* 배포
  * AWS - code deploy