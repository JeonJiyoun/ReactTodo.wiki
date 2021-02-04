# ✨React 로 구현한 To-do List✨

## Index
- [Setting](#setting)
- [React Design Pattern](#react-design-pattern)
  + [Presentational & Container Pattern](#1-presentational--container-pattern)
  + [Atomic Pattern](#2-atomic-pattern)
- [Redux](https://github.com/JeonJiyoun/ReactTodo/wiki/Redux)

## ⚙Setting
[Notion](https://www.notion.so/Webpack-Babel-Typescript-a488d838ff4047959f5b2440e233000b) 을 참고하여 
**React** 에 _TypeScript_, _Babel_, _Webpack_ 을 적용한 프로젝트 세팅을 완료 하였다.

- [x] Redux 적용하기



## 🎨React Design Pattern
### 1. Presentational & Container Pattern
<img src = "https://www.fullstackreact.com/assets/images/p/7-presentational-and-container-components/container-and-presentational.jpg" width="400px">

- __Presentational__ 컴포넌트
  > 데이터를 Props로 받아 화면에 보여주고 뿌려줌
  + __JSX__ 를 이용한 마크업 존재
  + render에 필요한 데이터는 이미 존재한다고 가정
  + 자체 DOM markup + style(css)
  + __UI__ 를 위한 state가 존재

- __Container__ 컴포넌트
  > 주로 데이터를 가져오고 상태를 관리
  + JSX를 이용한 마크업이 거의❌
  + Ajax 요청, HOC 등을 이용해 render에요한 __데이터를 Fetching__
  + 데이터와 연관된 서브 컴포넌트를 렌더링
  + __데이터 Fetching__ 등을 위한 state가 존재
  + 데이터의 소스역할 -> 거의 stateful

- ___폴더구조 Ex___
  > / 페이지 / index, container, presenter
  <img src = "https://user-images.githubusercontent.com/29085286/105580451-e49c6400-5dcf-11eb-8510-e9487280cd02.PNG" width = "200px">


### 2. Atomic Pattern
<img src = "https://media.vlpt.us/images/thsoon/post/28542730-8c62-4f10-bab5-ab31183fcc74/image.png" width = "400px">

> 뷰를 Atoms(원자) -> Molecules(분자) -> Organisms(유기체) -> Templates -> Pages 순으로 작은 것들을 만들고, 결합해 좀 더 큰 단위의 뷰를 만들어 나가는 디자인 시스템

- __장점__
  + 재사용 가능한 설계 시스템을 제공
  + 재사용의 효율을 높임
  + 디자인을 쉽게 수정할 수 있습니다.
  + 레이아웃을 이해하기 쉬어집니다.
  + 페이지를 처음부터 설계하는 시도가 있어, 페이지의 레이아웃의 이해가 오래감

- __단점__
  + 오랜 기간의 디자인 설계
  + depth가 깊은 폴더구조

<img src = "https://media.vlpt.us/images/thsoon/post/b9aa9272-b181-4831-9844-79e3f8124b3c/image.png" width = "600px">

- __Atoms__
  + 해당 설계의 최소 단위
  + form, input ,button 같은 HTML의 태그나 최소의 기능을 가진 기능의 커스텀 태그 컴포넌트

- __Molecules__
  + Atom들을 최소의 역할을 수행할 수 있게 합한 그룹
  + 입력을 받기 위한 form + label + input이 해당

- __Organisms__
  + 배치를 위한 layout 단위로 하나의 인터페스를 형성하는 그룹

- __Templates__
  + 실제 Organisms들을 레이아웃이나 데이터 흐름을 연결
  
- __Pages__
  + 정의된 Template에 데이터를 넣어 뷰를 완성시키는 단계