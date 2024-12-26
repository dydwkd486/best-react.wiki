# 모듈 소개

- 리액트 라이브러리인 리덕스 라이브러리에 대해 알아볼 것!
- 리덕스가 무엇인지, 왜 리덕스가 이랙트 생태계에 중요한지 그리고 리액트 애플리케이션에서 어떻게 사용하는지 알아볼 예정.
- 리덕스에 관련된 라이브러리 또는 툴인 리덕스 툴킷에 대해 살펴볼 예정

# 리액트 앱의 State에 대한 또 다른 관점

- 리덕스는 무엇일까?
- 어플리케이션을 변경하고 화면에 표시하는 데이터인 state를 관리하는 상태 관리 시스템
- 리덕스는 우리가 그런 데이터를 다수의 컴포넌트나 앱 전체에서 관리하도록 도와줌.
- 우리는 이미 useState, useReducer 등을 사용해보았고 변화하는 데이터를 관리할 수 있게 해봤음.
- 상태는 크게 3가지로 구분할 수 있음.
    1. 로컬 상태
    2. 크로스 컴포넌트 상태
    3. 앱 와이드 상태
- 이렇게 구분한것은 우리가 많이 보게 될 것들을 정의한 것 또는 우리가 많이 보는 상태를 구분해 놓은것 뿐임.
- 로컬 상태
    - 데이터가 변경되어서 하나의 컴포넌트에 속하는 UI에 영향을 미치는 상태
    - 보통 useState를 사용하는 것이 로컬 상태라고 생각하면 됩니다.
- 크로스 컴포넌트 상태
    - 다수의 컴포넌트에 영향을 미치는 상태
    - 예를 들어 모달 오버레이를 열거나 닫는 버튼이 있다면 모달 컴포넌트는 다수의 컴포넌트에 영향을 미칠 수 있음.
        - 모달의 여는 트리거는 정의에 따르면 모달 바깥에 있고, 모달 안쪽에 있는 버튼을 클릭하여 모달을 닫을 수 도 있음.
    - 다수의 컴포넌트가 협력해서 어떤 모달을 표시하고 안보이게 해줘야함.
    - 이때 useState나 useReducer를 이용해서 구현하고 prop을 넣어서 관리함.
    - 로컬 상태 보다 약간 복잡함!
- 앱 와이드 상태
    - 어플리케이션의 모든 컴포넌트에 영향을 미치는 상태
    - 예를 들면 사용자 인증이 있음.
    - 로그인하면 탐색바를 변경해야할수도 있음. →새로운 옵션을 표시하기 때문
    - 다른 많은 컴포넌트에도 영향을 미칠 수 있음.
    - useState나 useReducer를 이용해서 구현하고 props 전체에 함수를 넣어서 관리함.
- 리액트 컨텍스트는 리액트의 내장기능을 사용하여 크로스 컴포넌트 상태, 앱 와이드 상태를 쉽게 관리할 수 있음.
- 리덕스도 같은 문제를 해결 할 수 있음.
- 그러면 다수의 컴포넌트에 영향을 미치는 상태를 관리하는 리액트 컴포넌트가 있는데 왜 리덕스가 필요한가?

# 리덕스 대 리액트 컨텍스트

- 리액트 컨텍스트응 사용하여 context와 xontextProvider 컴포넌트를 중심으로 상태를 관리할 수 있음.
- 그러면 왜 리덕스가 필요할까?
- 하나의 어플리케이션에서 컨텍스트와 리덕스를 둘다 사용할 수 있음.
  - 전체적인 앱 와이드 상태에 리덕스를 사용하고, 앱에서 중요한 일부 다중 컴포넌트 상태에는 컨텍스트를 사용할 수 있음.
- 리액트 컨텍스트의 잠재적인 단점
  1. 리액트 컨텍스트를 사용하면 설정이 아주 복잡해 질 수 있고, 리액트 컨텍스트를 이용한 상태 관리가 상당히 복잡해 질 수 있음.
  2. 성능의 문제 -> 테마를 변경하거나 인증 같은 저빈도 업데이트에는 성능이 좋은데 데이터가 자주 변경되는 경우에는 좋지 않다고 언급함.
- 리액트 컨텍스트를 사용해서 부적절한 상태를 관리한다면 성능이 나쁠수 있다!
- 그렇다면 리액트 컨텍스트의 대안인 리덕스에 대해서 알아볼까요?

# 리덕스 작동 방식

- 리덕스의 동작 방식을 알아 봅시다.
- 리덕스는 어플리케이션에 있는 하나의 중앙 데이터 저장소입니다.
- 이 저장소는 한 개의 저장소만 가지고 있음. -> 어플리케이션의 모든 상태를 저장하고 있음.
- 모든 상태를 저장하고 있으니 관리하기가 어려울 것 같지만 저장소 전체를 항상 직접 관리 할 필요는 없음.!
- 저장소에 데이터를 저장해서 컴포넌트 안에서 이 데이터를 사용할 수 있음.
- 이러한 상태를 변경할때도 있는데 직접적으로 데이터를 조작하지 않고 리듀서 함수를 이용하여 저장소의 데이터를 변경합니다.
- 이미 useReducer 훅을 배웠지만 리듀서 함수와는 다릅니다.
- 리듀서 함수와 컨포넌트를 어떻게 연결할까?
  - 컨포넌트가 액션을 통해 발송합니다. 우리는 컨포넌트가 어떤 액션을 트리거 한다고 말할 수 있음.
- 액션들을 리듀서로 전달해서 액션에 원하는 것을 리듀서가 하게 됨.
- 리듀서는 새로운 상태를 중앙 데이터 저장소의 기존 상태를 대체함.
- 데이터 저장소의 상태가 업데이트되면 구독 중인 컨포넌트가 알림을 받게 되고 UI가 업데이트되는 식으로 동작
![image](https://github.com/user-attachments/assets/e9a560d8-9126-41a8-b4be-caaee3046381)
- 이제 어떤 모습인지, 코드로 확인해 봅시다!

# 핵심 리덕스 개념 탐색하기
- 리액트 프로젝트가 아닌 빈 폴더에서 시작 해보겠습니다.
- redux-dome.js 파일을 만들고, npm init을 통해 기본적인 node.js를 위한 세팅을 합니다.
- 그리고 redux 라이브러리를 설치 합니다. npm install redux 이렇게 터미널에 입력하면 됩니다.
- import로 리덕스를 불러오는데 node js import 방법으로는 require('redux') 이렇게 작성해야한다.
- 리덕스 라이브러리를 불러왔고, 여기에 저장소를 만들어합니다. -> createStore()를 호출하면 됩니다.
- 이제 데이터를 관리해야하기에 리듀서 함수를 추가해서 상태를 만들어 봅시다. -> countReducer라는 함수를 만듭니다.
  - 함수는 2개의 파라미터를 받고, 하나는 기존 상태와 나머지 하나는 발송된 액션이 됩니다.
  - 보통 state, action으로 매개변수 이름을 작성합니다.
  - return을 통해서 counter값으로 1을 추가하게 세팅하였습니다.
- 이 countReducer 함수를 createStore()에 넣어서 저장소에 세팅합니다.
- 이제 저장된 저장소에서 counter 값을 불러와야하기에 불러오는 리듀서 함수가 필요합니다.
  - getState() 함수를 호출하여 최신 상태를 받아온다.
  - store의 subscribe 메소드를 통해서 리듀서 함수를 불러와봅시다.
  - 처음에 실행이 안되는데 저장소에 counter 가 없었기때문이다. 초기값을 추가하면 이 부분은 해결된다.
- 이제 액션을 통해서 발송하고 저장소에 상태가 바뀌게 해봅시다.
  - dispatch 메소드를 통해서 액선을 발송합니다.
  - 액션은 식별자 역할을 하는 타입 프로퍼티를 가진 자바스크립트 객체 입니다.
- 이렇게 간단하게 데이터 저장소를 만들고, 저장소에 데이터를 만들고, 불러오고, 변경하는 것을 해봤습니다.
- 이제 좀더 자세히 알아 봅시다.
```
const redux = require('redux');

const counterReducer = (state = {counter:0}, action) => {
    return {
        counter : state.counter + 1
    };
};

count store = redux.createStore(counterReducer);

const counterSubscriber = () => {
    const latestState= store.getState();
    console.log(latestState);
}

store.subscribe(counterSubscriber);

store.dispatch({type:'increment'});

```

# 더 많은 리덕스 기본 사항

- 지금은 액션에 타입을 "increment" 으로 해놓았지만 사용은 안하고 있었고 증가하게 되어있음.
- 실제로 increment일때만 증가하게 바뀌려면?

```
const redux = require('redux');

const counterReducer = (state = {counter:0}, action) => {
    if (action.type === 'increment'){
        return {
            counter : state.counter + 1
        };
    }
    return state;
};

count store = redux.createStore(counterReducer);

const counterSubscriber = () => {
    const latestState= store.getState();
    console.log(latestState);
}

store.subscribe(counterSubscriber);

store.dispatch({type:'increment'});

```
- 위와 같이 작성해야한다.
- 이제 반대로 감소하는 액션을 만들어 봅시다.

```
const redux = require('redux');

const counterReducer = (state = {counter:0}, action) => {
    if (action.type === 'increment'){
        return {
            counter : state.counter + 1
        };
    }
    if (action.type === 'decrement'){
        return {
            counter : state.counter - 1
        };
    }
    return state;
};

count store = redux.createStore(counterReducer);

const counterSubscriber = () => {
    const latestState= store.getState();
    console.log(latestState);
}

store.subscribe(counterSubscriber);

store.dispatch({type:'increment'});
store.dispatch({type:'decrement'});

```
- 이제는 리액트 앱에서 리덕스를 사용하는 법을 배워봅시다.

# 새 프로젝트 준비하기
- 프로젝트 파일을 제공해 주는데 이것을 세팅하면 끝이 압니다~!

# 리액트용 리덕스 스토어 만들기
- 리덕스 스토어를 만들어 봅시다.
- 꼭 이렇게 할 필요는 없지만 src 폴더에 store 폴더를 만들어서 리덕스 관련 코드 파일을 관리합니다.
- 폴더안에 index.js 파일을 만듭니다. 이름은 꼭 이걸로 할 필요는 없습니다.
- index.js 파일에 리덕스 로직을 저장할 것입니다.
  - 스토어를 만들고, 리듀서를 만들 것입니다.
```
import { createStore } from 'redux';

const counterReducer = (state = { counter: 0 }, action) => {
  if (action.type === 'increment') {
    return {
      counter: state.counter + 1,
    };
  }

  if (action.type === 'decrement') {
    return {
      counter: state.counter - 1,
    };
  }

  return state;
};

const store = createStore(counterReducer);

export default store;
```
- 이렇게 리덕스 스토어를 제공해야합니다. 

# 스토어 제공하기
- 어떻게 제공을 할까?
- 보통 앱 전체를 렌더링하는 index.js 파일로 가면 최상단의 컴포넌트인 App이 있습니다.
- 여기에 Provider를 감싸서 저장소를 알려줄수있습니다.
- 추가로 store 폴더에 만든 index.js를 Provider에 연결해주면 됩니다.
```
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <Provider store={store}>
    <App />
  </Provider>
);
```
- 이제 저장소에서 데이터를 받을 수 있게 하였고, 구독, 액션을 발송할 수 있게 해봅시다!

# 리액트 컴포넌트에서 리덕스 데이터 사용하기
- 

# 내부 컴포넌트에서 Action을 Dispatch하기
- 