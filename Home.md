# 특화 PJT - 빅데이터(추천)

![image](https://user-images.githubusercontent.com/52556956/161884198-f07b88d7-0eb1-4206-ab5a-4fbe473193e0.png)

- 로컬 확인용 스웨거 https://localhost:8080/swagger-ui/index.html#/

### 팀원

- 강동원 : 와인 설문, 추천 페이지 , 데이터 전처리, Flask
- 김명섭 : 로그인,회원가입 페이지 , 마이페이지 
- 김용희 : 메인페이지, 와인 검색페이지, 와인 상세페이지, 와뮤 게시판, 상태관리 
- 정원식 : 백엔드API, 시큐리티, 토큰설정
- 이민정 : 백엔드API, CI,CD 

## 메인 페이지

![image](https://user-images.githubusercontent.com/52556956/161889489-051d35e3-da3f-4d9d-ad6f-b95473fcbdaa.png)

## 와인 리스트 필터,검색,정렬 페이지

- 와인전체 정보가 담긴 API 호출을 단 한번만 받은 후 순수하게 프론트에서만 필터,검색,정렬
- 필터 검색 정렬 API를 백엔드 분들이 만들어 주셨으나 API호출이 많을수록 성능에 무리가 생기므로 필터 API를 사용하지 않고 프론트단에서만 필터,검색,정렬을 사용

![image](https://user-images.githubusercontent.com/52556956/161393601-f79c738f-446b-418d-be8f-6f967d6a2f02.png)

## 다중 필터 검색 적용 후 

- 검색시 대소문자 상관없음
- 조건 선택, 키 입력 할때마다 바로 실시간 렌더링

![image](https://user-images.githubusercontent.com/52556956/161782922-b1c1efa5-2b66-48d9-87d6-eb2527aefd2f.png)

![image](https://user-images.githubusercontent.com/52556956/161754968-1e4dbe1d-f8fe-473c-967c-0eeaf6903dc6.png)

![image](https://user-images.githubusercontent.com/52556956/161782224-5469b3b9-df91-41b9-9446-da2d9fab846e.png)


## 무한스크롤링, 

- 한꺼번에 3700개 가량의 카드를 렌더하면 화면 멈춤, 그래서 해결책으로
- 처음에 5개 렌더링 하고 그 후 스크롤이 일정 부분 내려왔을때 와인카드를 5개씩 추가적으로 렌더링되게 설정 
- 스크롤이 생겼을 부터 up버튼 생성

![image](https://user-images.githubusercontent.com/52556956/161755561-90764d9f-ebd5-44c7-97dd-49ae2f76d2ad.png)

## 와인 상세 페이지

![image](https://user-images.githubusercontent.com/52556956/161445551-7f9d1a80-8c70-4998-b409-aceff75684b6.png)

![image](https://user-images.githubusercontent.com/52556956/161445625-3f47c5e8-5e7d-4dac-b4d3-e3939e08ae16.png)

![image](https://user-images.githubusercontent.com/52556956/161646295-9215bcb0-c64a-4593-8414-60e10c693fc9.png)

![image](https://user-images.githubusercontent.com/52556956/161644303-f5eacb67-ce83-4a9a-845f-8b41409691c3.png)



