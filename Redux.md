> 리액트 기본정리

https://www.notion.so/React-Redux-c1239ad6780f4a70a5fd52ad1f6815f2

## Redux ➕ TodoList

> 참고

[덕스패턴(1)](https://seoyoung612.tistory.com/35)   
[덕스패턴(2)](https://velog.io/@hwang-eunji/%EB%A6%AC%EB%8D%95%EC%8A%A4%EB%A6%AC%EC%95%A1%ED%8A%B8-Redux-with-React-7-%EB%8D%95%EC%8A%A4%ED%8C%A8%ED%84%B4)   
https://redux.js.org/tutorials/fundamentals/part-5-ui-react#presentational-and-container-components   
https://velog.io/@velopert/react-redux-hooks

### 1. Ducks 패턴🦆     
⚪ 기존 리덕스 폴더구조 > **구조**중심  
 -  ***action*** 폴더   
   ***reducer*** 폴더    
   ***store***   
   들을 **따로** 관리

- 한 기능과 관련된 여러개의 파일을 수정해야 함  

<br/>



🟢 덕스패턴 적용한 폴더구조 > **기능**중심      
![image](https://user-images.githubusercontent.com/29085286/106906590-ad6b7280-6740-11eb-88c4-5d0e282ba579.png)

- actionTypes, actions, reducer를 한 곳으로 모아 **하나의 모듈**로 관리
- 연관된 action types, action creator, reducer 들을 **하나의 파일**에 작성 
  + reducer : `export default`
  + action creator : `export`
  + action types : 접두사+액션이름으로 작성 (ex. todos/CREATE)
- 단일기능을 작성할때나 기능을 수정할 때 하나의 파일만 다루면 되므로 직관적인 코드작성이 가능




