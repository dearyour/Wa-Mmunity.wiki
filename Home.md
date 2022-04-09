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



