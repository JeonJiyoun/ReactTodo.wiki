> 리액트 기본정리

https://www.notion.so/React-Redux-c1239ad6780f4a70a5fd52ad1f6815f2

## Redux ➕ TodoList

> 참고

[덕스패턴(1)](https://seoyoung612.tistory.com/35)   
[덕스패턴(2)](https://velog.io/@hwang-eunji/%EB%A6%AC%EB%8D%95%EC%8A%A4%EB%A6%AC%EC%95%A1%ED%8A%B8-Redux-with-React-7-%EB%8D%95%EC%8A%A4%ED%8C%A8%ED%84%B4)   
https://redux.js.org/tutorials/fundamentals/part-5-ui-react#presentational-and-container-components   
https://velog.io/@velopert/react-redux-hooks

### 1. 🦆Ducks 패턴
- 연관된 action types, action creator, reducer 들을 **하나의 파일**에 작성 
  + reducer : `export default`
  + action creator : `export`
  + action types : 접두사+액션이름으로 작성 (ex. todos/CREATE)




