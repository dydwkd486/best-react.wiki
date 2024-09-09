### 컴포넌트의 모든 것

- 리액트 애플리케이션의 핵심 기술을 뽑는다면 컴포넌트를 뽑을수 있다고함.
- 재사용이 가능한 구성요소로 리액트 개발자가 생성할 수 있고, 차루 혼합하여 전반적인 UI를 구축 할 수 있음.
- 복잡한 UI를 관리하기 쉽도록 작게 분리하여 다른 UI로도 사용할 수 있게 해줌. -> 이게 컨포넌트 접근 방식이 강력하고 가장 인기가 많은 이유 중 하나
- 컴포넌트가 없다면 방대하고 복잡한 HTML 파일이 빠르게 축적되어 작업을 처리하기 어려워 질 수 있음. -> 근데 너무 많이 쪼개면 반대로 더 관리하기 힘들지 않을까 싶음.
- 코딩 변경을 애플리케이션의 다른 부분에서 실행해야할 수 도 있어서 오류의 가능성이 증가한다. -> 근데 또 너무 같은 코드를 공유에서 쓰면 다른곳에서 사이드이펙트가 발생할때도 있음. 이건 어떻게 해결할건데!
- 마지막 장점으로는 디자인과 개발 원칙을 따른다는 점이 대부분의 경우 장점으로 적용 -> 이 뜻이 각자 만드는 개발자 방식이 달라서 각자의 방식으로 코드 짜고 컴포넌트로 관리 할 수 있다는 뜻인듯?
- 이러한 컴포넌트같은 프론트엔드 프레임워크는 Angular, Vue, Svelte 등도 있고 앱으로는 플러터도 있음.

### 초기 프로젝트 구축
- 알아서 잘 세팅하시오!

### jsx와 리액트 컴포넌트
- JSX는 JavaScript Syntax Extension 임. 자바스크립트 문법 확장자
- 개발자로 하여금 보기는 편하지만, 브라우저에 바로 사용을 불가능함. 그래서 서버에서 변환 작업이 필요한 이유!
- App.jsx파일의 가장 중요한 점은 이것이 리액트 컴포넌트다! 라는 것! -> 근데 codesandbox는 jsx로 안되어있음
- 우리가 중요하게 봐야할 점은 2개
  1. 함수의 제목은 대문자로 시작해야한다.
  2. 함수에서 렌더링 가능한 값이 return 되어야한다.

### 첫 커스텀 컴포넌트 생성 및 활용
- Header 만들어보기 - 만들어 봤는데 codesandbox는 이미지가 깨짐
```
function Header() {
  return (
    <header>
      <img src="src/assets/react-core-concepts.png" alt="Stylized atom" />
      <h1>React Essentials</h1>
      <p>
        Fundamental React concepts you will need for almost any app you are
        going to build!
      </p>
    </header>
  );
}
```

### 세부과정: 컴포넌트와 파일 확장자
- jsx와 js가 있는데 둘다 리액트에서 컴포넌트로 사용가능하고 둘다 있다고 당황 할 필요 없음.
- jsx는 이거 리액트로 되어있어요~~ 하는 거니까 그렇구나~하고 그냥 이해하고 개발 하면 될듯


### 리액트의 컴포넌트 처리 과정 & 컴포넌트 트리 생성법
- 소스코드를 확인해보면 웹사이트 내용이 없는 것을 확인 할 수 있음.
- index.jsx 파일이 있는데 이게 작성한 변형된 리액트 코드임
- index.jsx 에 코드를 확인하면 index.html에 있는 root를 document.getElementById("root")를 통해서 찾고 그곳에 <App/> 를 렌더링 하게 되어있는 코드이다.

```
import ReactDOM from "react-dom/client";

import App from "./App";
import "./index.css";

const entryPoint = document.getElementById("root");
ReactDOM.createRoot(entryPoint).render(<App />);

```
- 개발자 도구를 변환된 코드를 확인할 수 있고 header, main 태그가 있는 것을 볼 수 있음. 
- 만들었던 커스텀 컴포넌트는 보이지 않음. 실제 렌더링 될때 DOM에 나타나지 않는다는점!
- 그래서 내장된 헤더와 겹치지 않게 대문자로 사용함. 이것 말고도 여러가지 내장된 요소들이 많이 있기에 대문자로 사용해야하고 구분해 놓음.


### 동적 값 출력 및 활용
- 동적으로 값을 출력하는 방법을 알려줌.
- 리액트에서는 {} 중괄호를 이용하여 값을 요소 태그 사이에 넣을 수 있음.
- 실제 아래과 같이 코드를 구현해 봄
```
const reactDescriptions = ["Fundamental", "Crucial", "Core"];

function genRandomInt(max) {
  return Math.floor(Math.random() * (max + 1));
}

function Header() {

  const description = reactDescriptions[genRandomInt(2)];
  return (
    <header>
      <img src="src/assets/react-core-concepts.png" alt="Stylized atom" />
      <h1>React Essentials</h1>
      <p>
        {description} React concepts you will need for
        almost any app you are going to build!
      </p>
    </header>
  );
}

function App() {
  
  return (
    <div>
      <Header />
      <main>
        <h2>Time to get started!</h2>
      </main>
    </div>
  );
}

export default App;

``` 
- 마지막에 상수로 꺼내어서 관리하면 더 깔끔하다는 것을 알려줌. -> 뭐 당연한 소리.


### 동적 HTML 속성 설정 & 이미지 파일 로딩
- 이미지와 같은 src의 위치를 속성에 바로 사용하는 것은 좋지 못함.
- 특히, 리액트의 경우 코드 변환과정중에 위치가 달라질수있고, 유실 될 수 도 있기에 이미지가 안나올수있음. -> 실제 그래서 codesandbox에서는 안나왔나봄.

```
import reactImg from "./assets/react-core-concepts.png";

const reactDescriptions = ["Fundamental", "Crucial", "Core"];

function genRandomInt(max) {
  return Math.floor(Math.random() * (max + 1));
}

function Header() {
  const description = reactDescriptions[genRandomInt(2)];
  return (
    <header>
      <img src={reactImg} alt="Stylized atom" />
      <h1>React Essentials</h1>
      <p>
        {description} React concepts you will need for almost any app you are
        going to build!
      </p>
    </header>
  );
}

function App() {
  return (
    <div>
      <Header />
      <main>
        <h2>Time to get started!</h2>
      </main>
    </div>
  );
}

export default App;

```
- 코드를 import로 불러와서 집어 넣어주면 잘 나오는 것을 확인함.
- 여기서 궁금한게 생김 css에서도 이미지를 넣기 위해 src를 사용하는 경우가 있는데 이때는 react에서 변환되었을때 문제가 되는 경우가 있음. 그래서 실제 업무에서 코드를 주석 처리하고 작업함. 이럴 경우를 어떻게 해결하면 좋을지 생각해 보면 좋을듯.


### prop(속성)으로 컴포넌트 재사용
- 컴포넌트의 장점인 재사용을 설명해줌.
- ccs라고 오타 발견
- 같은 컴포넌트를 사용할때 다른 데이터를 전달하고자 한다면 props를 통해서 전달하면 된다.
- 컴포넌트 함수에서도 props라고 불리는 하나의 매개변수를 통해 받을 수 있음.
- .을 이용하여 전달 된 값을 받아오면 됨.
- 이때 ...을 활용하여 코드를 작성하면 좀더 값을 빠르게 처리할 수 있음.
- 또한 매개변수에 중괄호로 값을 받으면 props. 을 안쓰고 바로 적용할 수 있기에 빠르게 코드 최적화를 할 수 있음.

### 파일에 컴포넌트 저장 및 좋은 프로젝트 구조 활용
- 현재 코드가 하나의 App.js에 다 작성이 되어있음. 지금은 상관없는데 나중에 너무 많은 양이 되면 나누어 놓은 것이 좋음.
- 필수는 아니지만 components 폴더안에 넣고 관리하면 좋음.
- 실제 영상에서도 components 폴더에서 관리하고 각 컴포넌트 이름을 그대로 사용하여 작성함. 이때 외부로 부터 받아올 수 있게 export default를 작성하는 것을 잊지 말자!

```
import reactImg from "../assets/react-core-concepts.png";

const reactDescriptions = ["Fundamental", "Crucial", "Core"];

function genRandomInt(max) {
  return Math.floor(Math.random() * (max + 1));
}

function Header() {
  const description = reactDescriptions[genRandomInt(2)];

  return (
    <header>
      <img src={reactImg} alt="Stylized atom" />
      <h1>React Essentials</h1>
      <p>
        {description} React concepts you will need for almost any app you are
        going to build!
      </p>
    </header>
  );
}

export default Header;
```
- 아래에 export default 해서 빼놓는것이 뭔가 더 깔끔해 보임.


### 컴포넌트 옆에 컴포넌트 스타일 파일 저장하기
- 이부분은 보기만 하고 넘어감. 우리 회사는 css를 하나로 합쳐서 작업하기 때문
- components안에 같이 관리하게 하는 것이 좋은 듯?
- 컴포넌트 스타일 파일을 나누었다고 해서 같은 영역에 css가 적용 안되는 것이 아님! 같이 적용된다는 점을 유의 하길 바람.
- css가 생기니 따로 또 폴더를 만들어서 관리하고 있음 -> 필수는 아니라고함.


### 컴포넌트 구성: 특별한 "children" prop
- 컴포넌트를 만들어서 안에 값을 작성하면 <TabButton>Component</TabButton> 안에 값은 children으로 값을 받을수 있음.
- 그래서 요소랑 같이 사용한다면 children을 안사용하는게 좋음. 겹치기 때문에
- 이게 컴포넌트 속성으로도 사용할 수있기에 두 방법을 다 알아두는 것이 좋음.


### 이벤트 처리하기
- 내장 요소도 결국 컴포넌트임 button에도 다양한 props가 존재함
- 다 사용은 안하겠지만 그중에 onClick을 사용하여 작업을 진행하심.


### 함수를 prop의 값으로 전달 받기
- prop를 통해서 함수를 받는 형식으로 코드 작성하는 것을 진행

```

export default function TabButton({ children, onSelect }) {
  return (
    <li>
      <button onClick={onSelect}>{children}</button>
    </li>
  );
}


import { CORE_CONCEPTS } from './data.js';
import Header from './components/Header/Header.jsx';
import CoreConcept from './components/CoreConcept.jsx';
import TabButton from './components/TabButton.jsx';

function App() {
  function handleSelect() {
    console.log('Hello World - selected!');
  }

  return (
    <div>
      <Header />
      <main>
        <section id="core-concepts">
          <h2>Core Concepts</h2>
          <ul>
            <CoreConcept
              title={CORE_CONCEPTS[0].title}
              description={CORE_CONCEPTS[0].description}
              image={CORE_CONCEPTS[0].image}
            />
            <CoreConcept {...CORE_CONCEPTS[1]} />
            <CoreConcept {...CORE_CONCEPTS[2]} />
            <CoreConcept {...CORE_CONCEPTS[3]} />
          </ul>
        </section>
        <section id="examples">
          <h2>Examples</h2>
          <menu>
            <TabButton onSelect={handleSelect}>Components</TabButton>
            <TabButton onSelect={handleSelect}>JSX</TabButton>
            <TabButton onSelect={handleSelect}>Props</TabButton>
            <TabButton onSelect={handleSelect}>State</TabButton>
          </menu>
          Dynamic Content
        </section>
      </main>
    </div>
  );
}

export default App;

```


### UI가 업데이트되지 않는 이유!
- 이제 버튼을 클릭했을때 값이 변하게 하려고 시도한다.
- let을 이용하여 버튼을 클릭하면 값이 변하게 코드를 작성하였지만 변화가 없다.
- 이유는 js가 세팅될때 딱 한번만 실행되고 그 값을 UI에 뿌려주고 변화하지 않기 때문이다.
- 버튼 이벤트로 log값을 확인할수는 있지만, 화면에 뿌려주는 부분은 변화가 없다!
- 이를 해결하기 위해서는 컴포넌트 함수가 재실행될 수있게 해야한다.
- 이때 (state)상태가 필용한것!

### 상태 관리 & 훅 사용법
- use로 시작하는 함수는 리액트 훅이다.
- Hook의 중요한 2가지 규칙
  1. 컴포넌트 함수 또는 커스텀 훅안에서 불러야함.
  2. 최상위에서 호출해야하는데 다른 내부 함수에 중첩되거나 if문 또는 loop도 안됨
- useState는 일부 컴포넌트에 연뎔괸 상태를 관리함.
- const [ selectedTopic, setSelectedTopic ] = useState('Please click a button'); 이런식으로 사용하면 됨.
- 이렇게업데이터된 값을 {selectedTopic}로 보여주면 끝!


### 조건적 콘텐츠 렌더링
- 조건적으로 보여주고 싶을때는 어떻게 해야할까요?
- 중괄호를 써서 삼항연산자를 사용해요. 
- && 연산자를 사용하여 출력하는 방법도 있습니다.
- if 조건문을 통해 useState값이 변화에 따라 값이 변하게 할 수 도 있다.,

```
  let tabContent = <p>Please select a topic.</p>;

  if (selectedTopic) {
    tabContent = (
      <div id="tab-content">
        <h3>{EXAMPLES[selectedTopic].title}</h3>
        <p>{EXAMPLES[selectedTopic].description}</p>
        <pre>
          <code>{EXAMPLES[selectedTopic].code}</code>
        </pre>
      </div>
    );
  }
```

