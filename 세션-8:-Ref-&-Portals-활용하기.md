# 모듈 소개 및 초기 프로젝트

- Ref가 무엇이지 배우고  ref기능을 사용하여 더 간단하게 Dom 요소들을 접근하고 접근으로 할 수 있는게 무엇이 있는지 다룸
- ref 기능을 사용해서 어떻게 state가 아닌 상태 값을 제어하고 언제 그런 경우들이 생기는지 볼 거임.
- 포탈은 무엇인지, 기능을 사용해서 어떻게 분리를 하는지 배울건데 실제 Dom에서 렌더링 되는 요소의 위치를 jsx코드에서 사용하는 위치와 분리 시키는 것

# Refs(참조) 소개: Refs(참조)로 HTML 요소 연결 및 접근

- Ref 란 리액트의 참조 값!
- useRef 훅을 통해 사용가능함.
- 참조가 가장 많이 사용되는 부분인 JSX 요소들과 연결할 수 있는 것임.
- 모든 리액트 컴포넌트들에서 사용 가능하고 ref 속성을 통해 자동적으로 가능함.

```jsx
const playerName = useRef();
<input ref={ playerName } type="text" />
```

- 생성된 참조 값들을 위해 우선 current 속성에 접근해야한다.
- ref는 상항 자바스크립트 객체, current속성을 가지고 있다.
- current에는 실제 참조 값을 가지고 있다. input 태그에 참조를 했다면 input 요소의 참조 값들도 가지고 있다.

# Refs(참조)로 DOM 제어

- 간혹 참조를 변경하는 경우가 있는데 Ref를 통한 참조만을 이용하는게 좋음.

# Refs(참조) VS State(상태) 값

- 참조는 처음에 연결에 아무것도 존재하지 않음.
- 참조는 바뀔때마다 컴포넌트 함수가 재실행되지 않음.
- 상태는 업데이트하면 컴포넌트가 재실행됨.
    - UI에 바로 반영되어야 하는 값들이 있을때만 사용해야함.

# 타이머 설정 & State(상태) 관리

- 상태를 추가하여 타이머 관련 세팅을 완료함.

# DOM 요소 연결 외 Refs(참조) 활용법

- 이부분이 중요한데 영상이 안틀어져서 볼 수 가..없어…

![image](https://github.com/user-attachments/assets/c8680792-542f-4581-a602-5d0c7eb323ad)

# 커스텀 컴포넌트로 Refs(참조) 전달

- 컴포넌트에서 ref값을 하려면 forwardRef를 사용해야함.
- 2번째 인자 값을 통해 전달 받습니다.
- 이름은 ref로 해야 리액트에서 인식할 수 있습니다.

```jsx
import React, { forwardRef, useRef } from "react";

const Input = forwardRef((props, ref) => {
  return <input type="text" ref={ref} />;
});

function Field() {
  const inputRef = useRef(null);

  function handleFocus() {
    inputRef.current.focus();
  }

  return (
    <>
      <Input ref={inputRef} />
      <button onClick={handleFocus}>입력란 포커스</button>
    </>
  );
}
```

# userImperativeHandle 훅으로 컴포넌트 API 노출시

- 실제로 개발을 할때 혼자하는 경우가 아닌 팀단위로 하게 되는데 이때 내가 만든 코드를 수정하는 것이 아닌 남이 만든 코드를 수정 할때가 있음.
- 이때 forwardRef를 통해 코드를 짜고 복잡해지면 참조가 되는 부분에 문제가 생길 수 있음.
- 예를들어, dialog 태그를 통해서 모달이 보이게 해놨는데, div태그로 변경해버리면 모달을 보여주는 부분이 실행이 안되게 됨.
- 이를 위해서 하나의 컴포넌트 내에서 참조 값을 가지게 하고 재사용성을 높이며, 개발자가 보기 편하게 할 방법으로 userImperativeHandle 훅을 이용함.

```jsx
import { forwardRef, useImperativeHandle, useRef } from "react";

const ResultModal = ({ result, targetTime }, ref) => {
  const dialog = useRef();

  useImperativeHandle(ref, () => {
    return {
      open() {
        dialog.current.showModal();
      },
    };
  });
  return (
    <dialog ref={dialog} className="result-modal">
);
```

- 여기서는 open이라는 이름을 정하고 넣음.
- 다시 말해서 current안에 open이라는 함수를 넣고 외부에서 사용할때, open를 불러오는 형식으로 진행하면 위에 이야기 했던 참조가 없어서 할 수 없는 이슈를 해결 할 수 있음.

# Portals(포탈) 소개 및 이해하기

- 포탈이 처음에는 뭐지 녹스 포탈 같은 뭔가 있는건가 함.
- 강사님은 모달이 나오는 위치가 마음에 안들어하심.
- body위에 모달이라는 id로 따로 보이게 하는 것이 코드적으로 깔끔하기 때문에 변경하고 싶은데 모달 자체를 옮기기 위한 방법을 Portals를 이용하면 된다고함.
- 이때 알게 되면 진짜 포탈이였네
![image](https://github.com/user-attachments/assets/e9708b95-6c78-497e-9f55-b9c72ff6d5d4)

```jsx
import { createPortal } from "react-dom";
```

- 포탈을 감싸고, 2번째 인수에 옮길 위치를 작성하면 끝!

```jsx
  return createPortal(
    <dialog ref={dialog} className="result-modal">
      {userLost && <h2>You lost</h2>}
      {!userLost && <h2>Your Score: {score}</h2>}
      <p>
        The target time was <strong>{targetTime} seconds.</strong>
      </p>
      <p>
        You stopped the timer with{' '}
        <strong>{formattedRemainingTime} seconds left.</strong>
      </p>
      <form method="dialog" onSubmit={onReset}>
        <button>Close</button>
      </form>
    </dialog>,
    document.getElementById('modal')
  );
```