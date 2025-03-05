
# 모듈소개

- 중요한 react 모범 사례들과 일반적인 패턴으로 정리해놓았습니다
- 필수적인 주요 모범 사례를 다시 살펴볼 것이며, 세로운 일반 패턴과 사용 예시들을 알아볼 예정입니다.
  - Compound Components pattern(합성 컴포넌트 패턴)
  - Render Props 패턴
  - 연관된 개념과 패턴들을 알아볼 예정.

# 프로젝트 개요

- 개발 서버로 시작하면 끝입니다.

# 컴파운드 컴포넌트 소개

- 컴파운드 컴포넌트는 react 컴포넌트로 스스로 동작하지 않는 독립적이지 않고 같이 동작하게 만들어 져있음.
  - 예를 들어보자면 select, option이라는 요소가 있음.
  - HTML에 내장된 요소이며, 별도로 사용하기에는 쓸모없는 요소입니다.
  - option 요소 를 select요소 안에 사용해서 드롭 다운 옵션을 정의할 수 있습니다.
  ```javascript
  <select>
    <option>option1</option>
    <option>option2</option>
    <option>option3</option>
    <option>option4</option>
  </select>
  ```
  - 이렇게 동작하는 것들을 컴파운드 컴포넌트 라고 할 수 있음. -> 함께 해야 동작하는것!
- react앱에서도 컴파운드 컴포넌트를 직접 만들 수 있음. 실제 데모 앱을 통해 만들어 봅시다.

  - 데모앱에서 아코디언을 만들 것입니다.
  - 이 아코디언은 주제들을 클릭하면 확장되고 열려있는 다른 요소들은 닫힘.
  - 각 요소들은 서로에 대해 알아야 어떻게 제어할 수 있는지 알 수 있음.
  - 동시에 모든 요소는 상당히 독립적이며, 원하는 대로 스타일 할 수 있음. 또한 요소에 전달하는 어떤 내용도 받을 수 있음.

- 단순하게 컴포넌트에 items를 받는 것이 아닌 children 프로퍼티를 사용하여 하드 코딩을 줄인다.
- className 프로퍼티를 받아서 디스트럭쳐링한다.

```javascript
// Accordion.jsx
export default function Accordion({ children, className }) {
  return <ul className={className}>{children}</ul>;
}
```

```javascript
// AccordionItem.jsx
export default function AccordionItem({ className, title, children }) {
  return (
    <li className={className}>
      <h3>{title}</h3>
      <div>{children}</div>
    </li>
  );
}
```

```javascript
//App.js
<main>
  <section>
    <h2>Why work with us?</h2>

    <Accordion className="accordion">
      <AccordionItem
        className="accordion-item"
        title="We got 20 years of experience"
      >
        <article>
          <p>You can&apos;t go wrong with us.</p>
          <p>
            We are in the business of planning highly individualized vacation
            trips for more than 20 years.
          </p>
        </article>
      </AccordionItem>
      <AccordionItem
        className="accordion-item"
        title="We're working with local guides"
      >
        <article>
          <p>We are not doing this along from our office.</p>
          <p>
            Instead, we are working with local guides to ensure a safe and
            pleasant vacation.
          </p>
        </article>
      </AccordionItem>
    </Accordion>
  </section>
</main>
```

# 컨텍스트 API로 멀티 컴포넌트 상태 관리하기

- 이어서 계속 만들어 봅시다.
  - 처음에는 항목들이 열리지 않고, 클릭하면 한개만 열리게 해봅시다.
  - 각각의 컴포넌트로 만들었기 때문에 모든 컴포넌트가 높은 구성성?을 갖고 있음.
  - Accordion 컴포넌트에 로직을 직접 추가할수없음.
- 컴포넌트의 어떤 항목이 열릴지 제어하는 핵심 로직을 추가할 수 있음.
  - React의 context 기능의 context API의 도움을 받아서 할 수 있음. -> createContext()
  - AccordionContext.Provider로 ul태그를 감싸서 반환할 예정.
  - Provider의 value 값을 설정하는데 Accordion 컴포넌트에 의해 관리 될 것임.
- 이렇게 세팅한 AccordionContext를 item에서 읽을 수 있게 해야겠죠?
  - useContxt를 통해서 AccordionContext를 불러오고 이를 export로 가져와 사용한다.
  - 이 중에 우리가 사용할 부분은 디스트럭쳐링해서 사용한다.

```javascript
// Accordion.jsx

const AccordionContext = createContext();

export function useAccordionContext() {
  const ctx = useContext(AccordionContext);

  if (!ctx) {
    throw new Error(
      "Accordion-related components must be wrapped by <Accordion>."
    );
  }

  return ctx;
}

export default function Accordion({ children, className }) {
  const [openItemId, setOpenItemId] = useState();

  function openItem(id) {
    setOpenItemId(id);
  }
  function closeItem(id) {
    setOpenItemId(null);
  }

  const contextValue = {
    openItemId,
    openItem,
    closeItem,
  };

  return (
    <AccordionContext.Provider value={contextValue}>
      <ul className={className}>{children}</ul>
    </AccordionContext.Provider>
  );
}
```

```javascript
// AccordionItem.jsx
export default function AccordionItem({ id, className, title, children }) {
  const { openItemId, openItem, closeItem } = useAccordionContext();

  const isOpen = openItemId === id;

  const handleOnclick = (id) => {
    if (isOpen) {
      closeItem();
    } else {
      openItem(id);
    }
  };

  return (
    <li className={className}>
      <h3 onClick={handleOnclick}>{title}</h3>
      <div
        className={
          isOpen ? "accordion-item-content open" : "accordion-item-content"
        }
      >
        {children}
      </div>
    </li>
  );
}
```

# 컴파운드 컴포넌트 그룹화

- 이제 상태 관리 로직을 개선해봅시다.
- 일단 열고 닫기를 하나로 합쳐 봅시다.

```javascript
// Accordion.jsx
function toggleItem(id) {
  setOpenItemId((prevId) => (prevId === id ? null : id));
}

const contextValue = {
  openItemId,
  toggleItem,
};
```

```javascript
// AccordionItem.jsx
  const { openItemId, toggleItem } = useAccordionContext();

  const isOpen = openItemId === id;

  return (
    <li className={className}>
      <h3 onClick={() => toggleItem(id)}>{title}</h3>
...
```

- 마지막으로 합성 컴포넌트 패턴이기에 개선할 것이 있음.
- AccordionItem 컴포넌트는 Accordion에서만 사용할 수 있게 해야함.
  - Accordion.Item 처럼 이름을 적고 AccordionItem.jsx를 추가하면 끝이남.
  - App.js에서도 AccordionItem 대신해 Accordion.Item 이름을 사용하면 더 알아보기 쉬워짐.

```javascript
import AccordionItem from "./AccordionItem.jsx";
// Accordion.jsx

Accordion.Item = AccordionItem;
```

# 재사용성 및 구성 가능성을 위한 추가적인 컴포넌트 추가하기

- Accordion 컴포넌트를 더 추가해서 보다 구성성 있고 재사용성 있게 만들 수 있음.
- 타이틀과 콘탠트 부분도 나누어 관리하는 것임!
- 이렇게 하면 각각의 클래스를 정의할 수 있는 점과 재사용성과 구성성?을 얻는다는 장점이 있음.

```javascript
//App.js
<Accordion className="accordion">
  <Accordion.Item className="accordion-item">
    <Accordion.Title className="accordion-item-title" id="experience">
      We got 20 years of experience
    </Accordion.Title>
    <Accordion.Content className="accordion-item-content" id="experience">
      <article>
        <p>You can&apos;t go wrong with us.</p>
        <p>
          We are in the business of planning highly individualized vacation
          trips for more than 20 years.
        </p>
      </article>
    </Accordion.Content>
  </Accordion.Item>
  <Accordion.Item className="accordion-item">
    <Accordion.Title id="local-guides" className="accordion-item-title">
      We are working with local guides
    </Accordion.Title>
    <Accordion.Content id="local-guides" className="accordion-item-content">
      <article>
        <p>We are not doing this along from our office.</p>
        <p>
          Instead, we are working with local guides to ensure a safe and
          pleasant vacation.
        </p>
      </article>
    </Accordion.Content>
  </Accordion.Item>
</Accordion>
```

# 컴파운드 컴포넌트로 작업할 때 교차 컴포넌트 상태 공유

- 이렇게 만들었지만 2가지 개선할게 있음.
  - title, content에 id를 설정하는 것.
  - 나머지 하나는 컴파운드 컴포넌트 처리했지만 AccordionItem를 여전히 사용할 수 있기에 이를 방지하기 위해서 하나의 js에 관리하면 되긴함. 다만 보기 나빠지니까 안한다고함.
- 처음에 있던 title, content에 id를 설정은 item에 id를 가지고 있는 createContext를 만들어서 관리하고 이용할 수 있게 하면 됨.

```javascript
///AccordionItem.jsx
const AccordionItemContext = createContext();

export function useAccordionItemContext() {
  const ctx = useContext(AccordionItemContext);

  if (!ctx) {
    throw new Error(
      "AccordionItem-related components must be wrapped by <Accordion.Item>."
    );
  }

  return ctx;
}

export default function AccordionItem({ id, className, children }) {
  return (
    <AccordionItemContext.Provider value={id}>
      <li className={className}>{children}</li>
    </AccordionItemContext.Provider>
  );
}
```

# 렌더 프롭(Render Props) 소개 및 사용하기

- Render Props란?
  - 함수를 값으로 children prop에 전달하면 어느 prop이든 상관 없습니다만 보통 주로 children prop을 이용함.
  - 함수를 정의하는 컴포넌트로 렌더를 반환할수있는 중요한 컴포넌트 이다.
- 말은 어려우니 한번 해봅시다. 검색 가능한 목록 컴포넌트를 만들어보자.
  - 검색 입력 필드가 나타나는 컴포넌트가 있어야함.
  - 여기에는 해당 목록에 전달된 항목들을 검색하는 로직이 포함되어야함.
  - 다른 종류의 데이터에 사용 될 수도 있어야하고, 검색 로직만을 포함하는 것이 매우 중요함.
  - 또한, 항목들이 렌더되는 것은 포함 되지 않아야함.
  - SearchableList.jsx를 만들고 해봅시다!

```javascript
//SearchableList.jsx
export default function SearchableList({ items }) {
  return (
    <div className="searchable-list">
      <input type="search" />
      <ul>
        {items.map((item, index) => (
          <li key={index}>{item.toString()}</li>
        ))}
      </ul>
    </div>
  );
}
```

- 더미데이터를 불러서 출력되게까지 해놓으면 일단 불러오기는 끝!

```javascript
//App.jsx

<section>
  <SearchableList items={PLACES} />
  <SearchableList items={["item 1", "item 2"]} />
</section>
```

- 보이는 것을 개선하기 전에 검색 로직부터 작업할 것이며 SearchableList에서 할 것임!

# React 앱에 검색 추가하기

- SearchableList에 검색 로직을 추가해보자!
- items으로 부터 받아온 값을 필터를 통해 값이 바뀌면 그 값이 출력되게 한다.

```javascript
//SearchableList.jsx
export default function SearchableList({ items }) {
  const [searchTerm, setSearchTerm] = useState("");

  const searchResults = items.filter((item) =>
    JSON.stringify(item).toLowerCase().includes(searchTerm.toLowerCase())
  );

  function handleChange(event) {
    setSearchTerm(event.target.value);
  }
  return (
    <div className="searchable-list">
      <input type="search" placeholder="Search" onChange={handleChange} />
      <ul>
        {searchResults.map((item, index) => (
          <li key={index}>{item.toString()}</li>
        ))}
      </ul>
    </div>
  );
}
```

- 테스트 해보면 "item 1", "item 2"은 잘 출력하는데 조금 복잡해진 PLACES 더미데이터는 오브젝트로 출력이 되고 있다.
  - 이를 Render Props가 도와줄 수 있다.!

# 렌더 프롭을 사용하여 검색 기능 구현하기

- children prop을 가져와서 항목을 렌더링하는 곳에 사용합니다.
- children를 함수로 사용하여 item을 전달하면 함수가 모든 항목에 실행되어 명확한 jsx코드를 반환하여, 특정 항목이 렌더링 되게 하는것!
- App에서 태그를 전달하면 됨! 첨부파일로 준 Place.jsx를 통해서 정리되게 하여 보내면 끝!

```javascript
// App.js
<SearchableList items={PLACES}>
  {(item) => <Place item={item} />}
</SearchableList>
```

# 동적으로 키 처리하기

- li태그에 key값을 처리 해야하는데 key 값도 넘겨줄 수 있게 코드를 작성하면 됨.
- itemKeyFn 프로퍼티를 만들고 이를 넘겨주면 됨.

```javascript
// App.js
<SearchableList items={PLACES} itemKeyFn={(item) => item.id}>
  {(item) => <Place item={item} />}
</SearchableList>
```

```javascript
//SearchableList.jsx
<ul>
  {searchResults.map((item) => (
    <li key={itemKeyFn(item)}>{children(item)}</li>
  ))}
</ul>
```

# 디바운싱 작업하기

- 가끔 사용하는 패턴으로 디바운싱!
  - 키보드를 누를때 마다 상태를 갱신하지 않고 트정 시간 임계값을 정의해서 사용자가 트정 시간 동안 입력을 멈추면 갱신하게 할 수 있는 기술
  - 이를 이용하면 http요청을 줄일 수 있음!
- useRef 훅을 이용하여 lastChange 변수를 만들고 이를 이용한다.
  - lastChange를 통해서 handleChange에 들어왔을때 값이 존재한다면 clearTimeout으로 초기화를 해준다.
  - 500ms 후에 요청이 될수있게 한다.
  - 그리고 null 처리를 하는건 타이머 식별자를 비워야하기 때문
    - 식별자를 안비우면 다음에 입력할때 동작을 안할 수 있기 때문.

```javascript
//SearchableList.jsx

const lastChange = useRef();

function handleChange(event) {
  if (lastChange.current) {
    clearTimeout(lastChange.current);
  }

  lastChange.current = setTimeout(() => {
    lastChange.current = null;
    setSearchTerm(event.target.value);
  }, 500);
}
```
