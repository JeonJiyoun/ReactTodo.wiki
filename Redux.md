> 리액트 리덕스 기본정리

https://www.notion.so/React-Redux-c1239ad6780f4a70a5fd52ad1f6815f2

## Redux ➕ TodoList

> 참고

[덕스패턴(1)](https://seoyoung612.tistory.com/35)   
[덕스패턴(2)](https://velog.io/@hwang-eunji/%EB%A6%AC%EB%8D%95%EC%8A%A4%EB%A6%AC%EC%95%A1%ED%8A%B8-Redux-with-React-7-%EB%8D%95%EC%8A%A4%ED%8C%A8%ED%84%B4)  
[리덕스Hooks](https://velog.io/@velopert/react-redux-hooks)    
[리덕스Typescript](https://velog.io/@velopert/use-typescript-and-redux-like-a-pro) 
[리덕스Persist](https://velog.io/@_jouz_ryul/LocalStorage-SessiongStorage-%EA%B7%B8%EB%A6%AC%EA%B3%A0-Redux-Persist)  
 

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

  _본 프로젝트에서는 덕스패턴을 적용함. `todo.ts` 참고_


### 2. Redux Hooks🎉 
**1️⃣ useSelector**  
 
`const result : any = useSelector(selector : Function, deps : any[])`  
- 리덕스 스토어의 상태에 접근 
- **selector** > connect의 mapStateToProps 와 비슷
- **deps** > 어떤 값이 바뀌었을 때 selector 를 재정의할지 설정   

**2️⃣ useDispatch**

`const dispatch = useDispatch()`   
- 컴포넌트 내에서 dispatch 사용
- **useCallback()** 과 사용하면 좋음
  + 태그요소에서 로직 분리하고 가독성을 높임

  ```
  const add = useCallback(() => {
    dipatch(addTodo());
  }, [dispatch]);
  return <AddButton onClickEvent={add}></AddButton>;`
  ```

### 3. Redux & Typescript🎊 
**1️⃣ RootState의 타입 지정**    
```
const rootReducer = combineReducers({
  counter
});

export default rootReducer;

export type RootState = ReturnType<typeof rootReducer>;
```

- RootSTate를 useSelector 내의 state의 타입으로 사용함


**2️⃣ Action 타입 지정**
```
type TodoActionTypes = ReturnType<typeof addTodo> &
  ReturnType<typeof updateTodo> &
  ReturnType<typeof toggleTodo> &
  ReturnType<typeof removeTodo>;
``` 

- 해당 ActionType을 리듀서함수 인자(action)의 타입으로 사용


**3️⃣ Data 타입 지정**
```
export interface TodoItemDataType {
  id: string;
  text: string;
  date: string;
  done: boolean;
}
```
- Store에 저장될 데이터 타입


[**4️⃣ Redux Persist**](#4-Redux-Persist)



### 4. Redux-Persist
- redux에서 localstorage와 sessiongstorge에 state를 저장하고 reducer를 업데이트하게 해주는 기능을 제공
- localstorage에 state를 저장하여 브라우저에 변화 (탭을 닫거나 새로고침)가 있더라도 저장된(caching된) 데이터로 reducer가 업데이트 해주는 기능을 제공    
- modules > index.ts  
  <img src="https://user-images.githubusercontent.com/29085286/107106824-e7d42d00-6870-11eb-9d44-9bb05c3d3bc0.png" width="450px">
  
- App.tsx    
  <img src="https://user-images.githubusercontent.com/29085286/107106834-f7537600-6870-11eb-9c18-d85b740fedf0.png" width="350px">