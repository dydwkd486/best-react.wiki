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

- 증가, 감소 버튼을 만들고 이버튼을 클릭할때 counter가 증가, 감소 하게 해보자.
- 이때 useDispatch 훅을 사용한다.
- 증가 감소 관련 핸들을 만들고 dispatch에 타입을 설명하여 연결한다.
- onClick에 같이 연결시키면 설정이 끝이나고 실제 화면에도 적용이 되는 것을 확인 할 수 있다.

```
import { useSelector, useDispatch } from 'react-redux';

import classes from './Counter.module.css';

const Counter = () => {
  const dispatch = useDispatch();
  const counter = useSelector(state => state.counter);

  const incrementHandler = () => {
    dispatch({ type: 'increment' });
  };

  const decrementHandler = () => {
    dispatch({ type: 'decrement' });
  };

  const toggleCounterHandler = () => {};

  return (
    <main className={classes.counter}>
      <h1>Redux Counter</h1>
      <div className={classes.value}>{counter}</div>
      <div>
        <button onClick={incrementHandler}>Increment</button>
        <button onClick={decrementHandler}>Decrement</button>
      </div>
      <button onClick={toggleCounterHandler}>Toggle Counter</button>
    </main>
  );
};

export default Counter;
```

# 클래스 기반 컴포넌트가 있는 리덕스

- 클래스 기반 컴포넌트에 관해 간략하게 설명할것임.
- 요즘은 함수 컴포넌트를 많이 사용함. 그래도 클래스 컴포넌트를 사용하는 프로젝트가 많이 있음.
- 훅을 사용해서 작업을 했는데 훅을 사용할 수 없음.
```
const mapStateToProps = state => {
  return {
    counter: state.counter
  };
}

const mapDispatchToProps = dispatch => {
  return {
    increment: () => dispatch({ type: 'increment' }),
    decrement: () => dispatch({ type: 'decrement' }),
  }
};

export default connect(mapStateToProps, mapDispatchToProps)(Counter);
```


```
class Counter extends Component {
  incrementHandler() {
    this.props.increment();
  }

  decrementHandler() {
    this.props.decrement();
  }

  toggleCounterHandler() {}

  render() {
    return (
      <main className={classes.counter}>
        <h1>Redux Counter</h1>
        <div className={classes.value}>{this.props.counter}</div>
        <div>
          <button onClick={this.incrementHandler.bind(this)}>Increment</button>
          <button onClick={this.decrementHandler.bind(this)}>Decrement</button>
        </div>
        <button onClick={this.toggleCounterHandler}>Toggle Counter</button>
      </main>
    );
  }
}
```
- 보고 대충 따라 했는데 이해하기 어려웠음..

# 작업에 페이로드 연결하기
- 지금까지 action만 간단하게 보내봤었음. 타입만 있었지 다른 것은 없었음.
- 실제로 사용하면 다른 것들을 추가로 전달하는 action을 만들어 보고 싶을거임.
- 이번에 5씩 증가하는 버튼을 만들어 보자!
  - 간단하게 5가 증가하는 타입을 만들어 볼 수 있음. -> 다만 이것은 확장성을 고려하지 않은 거임
  - 우리가 지원하고 싶은 모든 가능한 값을 예츨 할 수 없음.
  - 이를 위해서 action에서 값을 넘겨 받으면 되는데 예를 들어 amount를 입력하여 증가 시킬 수 있음.
  - dispatch에서 amount에 5라는 값을 타입과 같이 넘겨 주면 된다.

```javascript
import { createStore } from 'redux';

const counterReducer = (state = { counter: 0 }, action) => {
  if (action.type === 'increment') {
    return {
      counter: state.counter + 1,
    };
  }

  if (action.type === 'increase') {
    return {
      counter: state.counter + action.amount,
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

  const increaseHandler = () => {
    dispatch({ type: 'increase', amount: 10 });
  };

```
- 이렇게 하면 버튼을 통해 10씩 증가하는 버튼으로 변경도 쉽게 할 수 있다.

# 여러 State 속성 작업하기

- 지금까지 싱글 카운터 벨류로만 작업을 함.
- 이제 다른 value값도 만들어서 작업을 해봅시다.
- 토글 카운터 버튼을 클릭하면 카운터가 사라지고 다시 클릭하면 나타나게 해봅시다.
- 원래는 리덕스가 아닌 useState로 관리할 것임. 왜? 카운터가 보이거나 숨기는건 이 컴포넌트에서만 관심이 있는 것이기 때문!
- 다만, 지금은 연습하는 것이기에 리덕스로 해봐요 찡긋
- 먼저 초기 상태에 showCounter를 true로 만들어 줍니다. 이를 initialState 상수로 따로 관리하죠
- 증가, 감소에서는 state의 showCounter값을 그대로 가게 합니다.
- 다만 toggle이라는 타입이 오면 showCounter값이 false가 될 수 있게 해주면 됩니다.
- useSelector에 toggleCountHandler를 만들고 온클릭에 연결시켜주면 됩니다.

```
import { createStore } from 'redux';

const initialState = { counter: 0, showCounter: true };

const counterReducer = (state = initialState, action) => {
  if (action.type === 'increment') {
    return {
      counter: state.counter + 1,
      showCounter: state.showCounter
    };
  }

  if (action.type === 'increase') {
    return {
      counter: state.counter + action.amount,
      showCounter: state.showCounter
    };
  }

  if (action.type === 'decrement') {
    return {
      counter: state.counter - 1,
      showCounter: state.showCounter
    };
  }

  if (action.type === 'toggle') {
    return {
      showCounter: !state.showCounter,
      counter: state.counter
    };
  }

  return state;
};

const store = createStore(counterReducer);

export default store;
```

```
import { useSelector, useDispatch } from 'react-redux';

import classes from './Counter.module.css';

const Counter = () => {
  const dispatch = useDispatch();
  const counter = useSelector((state) => state.counter);
  const show = useSelector((state) => state.showCounter);

  const incrementHandler = () => {
    dispatch({ type: 'increment' });
  };

  const increaseHandler = () => {
    dispatch({ type: 'increase', amount: 10 });
  };

  const decrementHandler = () => {
    dispatch({ type: 'decrement' });
  };

  const toggleCounterHandler = () => {
    dispatch({ type: 'toggle' });
  };

  return (
    <main className={classes.counter}>
      <h1>Redux Counter</h1>
      {show && <div className={classes.value}>{counter}</div>}
      <div>
        <button onClick={incrementHandler}>Increment</button>
        <button onClick={increaseHandler}>Increase by 10</button>
        <button onClick={decrementHandler}>Decrement</button>
      </div>
      <button onClick={toggleCounterHandler}>Toggle Counter</button>
    </main>
  );
};

export default Counter;
```
- 이런식으로 다른 value를 관리할 수 있음!

# 리덕스 State를 올바르게 사용하는 방법
- Redux가 기존의 state를 대체하는 데 사용하는 완전히 새로운 객체인 새 snapshot을 항상 반환해야 합니다.
- 중요한것은 기존 state와 병합되지 않고, 기존state를 덮어 쓴다는 것!
- 그렇다면 counter에 엑세스하여 증가시키면 안되나? -> 이렇게 하면 동작은 잘함. 하지만 하면 안됨 -> 이유는 객체와 배열은 자바스크립트에서 참조 값이기때문에 뜻하지않게 기존의 state를 재정의하거나 변경하기 쉽기때문!
  - 이로인해서 예측 불가능한 동작이 발생하고 디버깅하는데 어려움을 겪을 수 있음.
  - 버그가 발생하지 않더라도 state 동기화되지 않는 더 큰 애플리케이션에서 예기치 않은 부작용이 생길 수 있음.
  - 갑자기 UI가 더이상 state를 정확히 반영하지 않을 수 있음.
- **간단한 규칙인 state를 변형시키지 않는 다는 것을 명심하기!**
- **중첩된 객체를 복사하거나 삭제할 때는 항상 새로운 객체를 반환 하기**

# 리덕스 도전과제 및 리덕스 툴킷 소개
- 간단하게 기초를 배워보았고 리덕스를 올바르게 사용하려면 더 복잡해 진다고함.
- 이제 설정하고 관리하기가 조금더 쉬운 방법을 알려준다고함.
- 이걸하기 전에 현재까지 배운것을 토대로 몇가지 문제점을 알아봅시다.
  - 애플리케이션의 규모가 커질수록 관리해야하는 리덕스의 상태가 늘어납니다. 이때 액션 타입에 문제가 생깁니다.
    - 액션의 타입은 식별자를 말하며, 오타가 나면안됩니다.
    - 또한 여러 개발자가 작업을 하기에 서로 다른 액션을 만드는데 이게 겹치는 경우가 생겨 충돌이 발생할 수 있습니다.
    - 이런 식발자들을 한 번 정의해놓고, 정의한 이름을 사용하면 좋음! -> 자바스크립트를 이용하면 가능함!
  - 저희가 여기서 관리하는 데이터의 양과 관련 있음.
    - 데이터와 상태가 많을 수록 상태 객체도 점점 커지고 모든 상태 속성을 유지하기 위해서 계속 관리해줘야함.
    - 또한 리듀서 함수의 길이가 점점 길어짐. -> 이러다 유지할 수 없을 만큼 리덕스 파일이 거대해 질 수 있음. -> 이건 리액트 컨택스트와 같은 단점.
    - 상태의 변경 불가성과 관련이 있는데 항상 새로운 상태 스냅숏을 반환해야한다는 것!, 이미 존재하는 상태를 함부로 바꾸면 안된다는 것!
- 식별자에 오타를 내기 싫다면 상수로 만들어서 하는 방법이 있고, redux toolkit을 이용하여 리덕스를 더 편하게 작동할 수 있게 할 수 있음.

# State 슬라이스 추가하기
- 