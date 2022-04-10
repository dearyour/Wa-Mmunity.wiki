# 특화 PJT - 빅데이터(추천)

![image](https://user-images.githubusercontent.com/52556956/162584677-8f163d81-777a-46c9-89bf-44b6c36e01c2.png)

- 로컬 확인용 스웨거 https://localhost:8080/swagger-ui/index.html#/

### 팀원 

- 강동원 : 와인 설문, 추천 페이지, WineData 분석 ,Flask
- 김명섭 : 로그인,회원가입 페이지 , 마이페이지 
- 김용희 : 메인페이지, 와인 검색페이지, 와인 상세페이지, 와뮤 게시판, 상태관리 
- 정원식 : 백엔드API, 시큐리티, 토큰설정
- 이민정 : 백엔드API, CI/CD, Server

## 로그인
![image](https://user-images.githubusercontent.com/52556956/162584234-80312d26-e543-4c8c-93b8-25bcee8f6e02.png)


## 메인 페이지

![image](https://user-images.githubusercontent.com/52556956/162584281-8cc11d87-d421-4dd5-b884-0035e66c4c79.png)


## 와인 리스트 필터,검색,정렬 페이지

- 와인전체 정보가 담긴 API 호출을 단 한번만 받은 후 순수하게 프론트에서만 필터,검색,정렬
- 필터 검색 정렬 API를 백엔드 분들이 만들어 주셨으나 API호출이 많을수록 성능에 무리가 생기므로 필터 API를 사용하지 않고 프론트단에서만 필터,검색,정렬을 사용

![image](https://user-images.githubusercontent.com/52556956/162584324-ea5a3e15-5b48-4f39-9be8-e836756bc3ca.png)

## 다중 필터 검색 적용 후 

- 검색시 대소문자 상관없음
- 조건 선택, 키 입력 할때마다 바로 실시간 렌더링

![image](https://user-images.githubusercontent.com/52556956/162584390-3b0869c4-661b-4249-838f-cf2f097a6414.png)

![image](https://user-images.githubusercontent.com/52556956/162584422-3d7956f5-0b4a-4e1a-b362-5824622fa224.png)


## 무한스크롤링, 

- 한꺼번에 3700개 가량의 카드를 렌더하면 화면 멈춤, 그래서 해결책으로
- 처음에 5개 렌더링 하고 그 후 스크롤이 일정 부분 내려왔을때 와인카드를 5개씩 추가적으로 렌더링되게 설정 
- 스크롤이 생겼을 부터 up버튼 생성

![image](https://user-images.githubusercontent.com/52556956/162584438-bbb7c8a5-1795-4d21-8ba2-ea63fa2dcfff.png)

## 와인 상세 페이지

![image](https://user-images.githubusercontent.com/52556956/162584462-f1df5ba8-9596-4b60-9fe6-c9e18484ff22.png)

- 와인 정보 안내

![image](https://user-images.githubusercontent.com/52556956/162584796-09f3a8e5-3cca-43c2-9d56-f7c20d48c996.png)

- 와인 리뷰를 남기면 실제 평점에 반영되고 최근 리뷰수도 카운트가 증가한다.

![image](https://user-images.githubusercontent.com/52556956/162584522-574b949a-def9-4c7f-b8a4-299a87258129.png)

![image](https://user-images.githubusercontent.com/52556956/162584557-31d9210e-c162-47f8-93ff-54d6a6f7acf9.png)

## 와인 추천 
![image](https://user-images.githubusercontent.com/52556956/162584633-f555b41d-5985-4cad-a37b-633200557bc9.png)

![image](https://user-images.githubusercontent.com/52556956/162584644-3742d86c-5b99-4e8e-b81a-4cfa90655c81.png)

![image](https://user-images.githubusercontent.com/52556956/162584657-6f9cf2ca-8757-4c10-af47-da6d014d073a.png)

## 와뮤 게시판

- 우측 가장 많은 리뷰순 7개 나열 

![image](https://user-images.githubusercontent.com/52556956/162584579-7af301c9-f3da-424c-a519-b2725a039ce0.png)

![image](https://user-images.githubusercontent.com/52556956/162584591-a960cae3-c40a-4549-a11f-932adffe1b5f.png)



```js
  const __GetWineState = useCallback(() => {
    return axios({
      method: "GET",
      url: process.env.BACK_EC2 + "wine",
      // url: "http://j6a101.p.ssafy.io:8080/api/wine",
    })
      .then((res) => {
        console.log(res);
        setWines(res.data.object);
        return res.data;
      })
      .catch((err) => {
        return err;
      });
  }, []);

  useEffect(() => {
    __GetWineState();
    dispatch(feedAction.getFeed());
  }, [__GetWineState, dispatch]);
```
get요청한 API 무한호출할 때
디펜던시를 잘못 건 경우가 많다.
그럴경우 처음 get 호출한 API의 res.data를 useState에 setWines해서 그 wines변수를 
하위 컴포넌트에서 사용하다가
특정 필터 조건이 적용됬을때
다시 리렌더 되서 무한 호출되는 경우가 있는데

이경우 첫 get 호출한 API의 res.data를  useState로 setWines 하고 
그리고 dispatch(feedAction.getFeed()); 로 res.data를 리덕스에도 저장한다 


```js
  const feedstate = useSelector((state: RootState) => state.feed.items);
  const applyFilters = useCallback(() => {
    let updatedList = feedstate;
    console.log(updatedList);

    // Rating Filter
     if (selectedRating) {
      updatedList = updatedList.filter(
        (item: any) =>
          item.ratingAvg >= parseFloat(selectedRating) &&
          item.ratingAvg <= parseFloat(selectedRating) + Number(0.6)
      );
    }
    ...~~
  }
```
여기서 3번째줄에 feedstate 를 필터 리렌더가 일어났을때 초기값으로 설정해줘야한다
만약 feedstate가 아니라 res.data로 저장한 ustState의 wines 를 직접 받아오면
필터되고 다시 applyFilters 함수가 실행됬을때
이미 해당 wines가 줄어들어서 다시 가격값을 상승시킬때나 다른 카테고리를 클릭했을때
그 줄어든 상태값에서 다시 필터가되서 처음 데이터 기준 필터가 되는것이아니라
필터된 데이터에서 다시 필터되는 상황이 온다 . 
그러므로 초기 전체 호출된 온전한 값을 리덕스에 넣고
다시 applyFilters가 실행됬을 때 다시 리덕스의 온전한 값을 받아와서
새로운 updatedList 로 필터를 해줘야한다.
useState는 값이 변형되고 redux의 저장된 값은 다시 dispatch를 하지 않는 이상 변형되지 않는다.


![image](https://user-images.githubusercontent.com/52556956/162110227-d49ef896-eed3-4093-a0df-b27488b426d4.png)




