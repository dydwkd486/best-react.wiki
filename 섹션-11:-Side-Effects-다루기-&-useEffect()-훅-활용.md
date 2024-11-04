# 모듈 소개& 초기 프로젝트

- PlacePicker(장소 검색기) 앱에서 작업합니다.
- 가고 싶은 곳은 고르고 가고 싶지 않은 곳은 지웁니다.
- 리액트 앱에서의 side effect(부수 효과)를 배울 것이다.
    - 언제 리액트의 useEffect 훅을 사용하는게 좋은지 배울 것이다.
- 사용방법을 배우고, 의존성 모듈의 정의와 관리 방법, useEffect를 사용하면 안되는 상황에 대해서 배울 것!
- 초기 프로젝트를 준비했는데 사실 이미 잘 작동하고 있다고함.
- 이번 수업을 통해서 개선하고 몇가지 기능을 추가할 예정.

# Side Effect(부수 효과)가 무엇인지 예시를 통한 소개

- side effect(부수 효과)가 정확히 무엇일까요?
    - 앱이 제대로 동작하기 위해 실행되지만 현재의 컴포넌트 렌더링 과정에 직접적인 영향을 미치지않는 작업라고 할 수 있음.
    - 리액트 앱에서 보면 꼭 실행되어야만 하는 작업이지만, 현 컴포넌트 렌더링 과정에 직접적으로 즉각적인 영향을 미치지 않는 것!
    - 예를 들어서 설명하기 시작함.
        - 거리 순으로 정리하려고 하는데, 데이터는 준비되어있지만 사용자의 위치를 알아내야함.
        - navigator 객체의 사용하여 브라우저가 해당 브라우저 내에서 구동되는 자바스크립트 코드에 노출시키는 객체이기도함.
            - 이 전세계적으로 사용가능한 navigator 객체에 공간 위치 객체를 붙여주고 웹사이트 사용자의 현재 위치를 호출할 수 있도록 getCurrentPosition 메소드를 붙여넣음.
            - 이 메소드를 호출하게 되면 사용자는 위치 제공 여부 확인을 요구받게 되고 동의를 받았을 경우 위치 파악이 진행됨
        - loc.js 에서 sortPlacesByDistance를 가져와서 여기로 호출하는 것
        - 기억해 두셔야 할 것은 이 함수는 브라우저로부터 호출받는 것이고 사용자의 위치가 포함된 객체를 우리에게 주는 것 또한 브라우저라는 것
    - 사용자의 위치를 파악하는 이 코드는 직접적으로 연관되어 있지 않음.
    - 즉각적으로 완료되는 않지만 콜백 함수는 미래의 언젠가 호출되기는 하겠지만 그건 아마도 이 앱 컴포넌트의 함수가 이미 모두 실행된 이후일 것. 이것을 부수 효과라고함.

```jsx

    navigator.geolocation.getCurrentPosition((position) => {
    const sortedPlaces = sortPlacesByDistance(
      AVAILABLE_PLACES,
      position.coords.latitude,
      position.coords.longitude
    );
  });
```

# Side Effect(부수 효과)의 잠재적 문제: 무한 루프

- 이렇게 받아온 데이터 useState를 통해서 상태에 넣습니다.
- availablePlaces와 setAvailablePlaces 업데이트 기능을 관리합니다.
- setAvailablePlaces 을 통해서 값을 받았는데 이때 무한 루프가 발생합니다.
- 상태가 업데이트가 되면 상태가 포함된 컴포넌트 함수를 재실행하라는 것과 같은데 이 경우에는 앱 컴포넌트이기에 재실행이 됩니다.

```jsx
  const [availablePlaces, setAvailablePlaces] = useState([]);

  navigator.geolocation.getCurrentPosition((position) => {
    const sortedPlaces = sortPlacesByDistance(
      AVAILABLE_PLACES,
      position.coords.latitude,
      position.coords.longitude
    );

    setAvailablePlaces(sortedPlaces);
  });
```

# useEffect를 사용하는 Side Effect(부수 효과)

- 가장 먼저 해야하는것은 리액트에서 useEffect를 가져오는 것
- useEffect는 두 개의 인수를 필요로함.
- 첫번째 인수로는 부수 효과 코드를 묶어줄 함수
- 두 번째 인수로 dependency(의존성) 배열을 만들어 해당 Effect 함수에 넣어 주어야 함.
- 중요한점 : 앱 컴포넌트 함수의 실행이 모두 완료된 이후에 실행되기 때문에 useEffect안에 있는 코드가 즉시 실행되지 않는다는 점.
    - JSX 코드가 반환된 후의 시점에서야 useEffect에 전달해둔 부수 효과 함수를 리액트가 실행시킨다는 것
- 상태를 업데이트해줬으니 Effect함수도 다시 실행되지만 의존성 배열이 들어오는데, 의존성 배열을 정의해주는데 누락되지 않도록 정의해줘야한다.
- 의존성 값이 변화가 있을 경우 재실행이 되는 것!
- 현재 의존성이 없기때문에 변화할 수 없음!
- 그래서 앱 컴포넌트 함수가 처음 실행된 이후에는 단 한번 실행된다.
- 이후에는 Effect 함수가 실행되는 일은 없음!
- 의존성 배열을 누락하면?
    - 무한으로 즐겨요~ 다시 시작함.

```jsx
  const [availablePlaces, setAvailablePlaces] = useState([]);

  useEffect(() => {
    navigator.geolocation.getCurrentPosition((position) => {
      const sortedPlaces = sortPlacesByDistance(
        AVAILABLE_PLACES,
        position.coords.latitude,
        position.coords.longitude
      );

      setAvailablePlaces(sortedPlaces);
    });
  }, []);
```

# 모든 Side Effect(부수 효과)가 useEffect를 사용하지 않는 이유

- 모든 부수 효과가 useEffect의 사용을 필요로 하지는 않으며 useEffect의 과한 사용이나 불필요한 곳에서의 사용은 좋지 않다는 것
- 앱 또는 그 외의 컴포넌트가 실행된 이후 추가적인 실행이 진행되는 방식이라는 것
- 예시로 로컬 스토리지를 이용하여 useEffect를 사용하지 않고도 할 수 있는 것을 알려줍니다.
- 

# useEffect가 필요 없는 경우: 다른 예시

- localStorage에 저장하는 방법을 하는데 이때 useEffect를 이용하여 저장을 함.

```jsx

useEffect(()=>{
	const storedIds = JSON.parse(localStorage.getItem('selectedPlaces')) || [];
	const storedPlaces = storedIds.map((id) =>
	  AVAILABLE_PLACES.find((place) => place.id === id)
	);
	
	sePickedplaces(storedPlaces)
},[])
```

- 이 방법은 불필요한 useEffect의 예시!
- 왜냐? 콜백함수가 사용되는 것도 아니고 데이터를 즉시 불러오기에 굳이 useEffect를 사용할 필요가 없음.
- 차라리 초기 값을 넣는 코드 보다 위에다 정의하면 좋음.
- 그리고 그 값을 상태에다 넣어줌!
- 앱 컴포넌트 함수의 밖으로 이동시켜서 이 코드 파일이 처음으로 분석되고 실행되는 때에 앱의 전체 사이클에서 단 한 번의 시점에만 작동하도록 할 수도 있음.
- 안에 있으면 결국 컴포넌트 함수가 실행될때 마다 작동하기에 퍼포먼스의 낭비일 뿐이라고함.

```jsx
const storedIds = JSON.parse(localStorage.getItem('selectedPlaces')) || [];
const storedPlaces = storedIds.map((id) =>
  AVAILABLE_PLACES.find((place) => place.id === id)
);

function App() {
  const [pickedPlaces, setPickedPlaces] = useState(storedPlaces);
```

# useEffect를 활용하는 다른 적용 사례

- 다른 사례로 의존성 관련하여 중점적으로 이야기 한다고함.
- 모달을 임의로 open, close를 레퍼를 만들어서 했었는데 이를 useEffect로 하겠다고 함.
- 먼저  open, close관련하여 상태로 하나 만들고 변경함.

```jsx
const [modalIsOpen, setModalIsOpen] = useState(false);
```

이어서 다음 강의에서 설명한다고함.

# 브라우저 API를 싱크를 위한 useEffect 활용

- 처음에는 if문으로 그냥 해보는데 open의 조건에 따라서 되게 한다.
- 근데 오류가 나온다.
    - 이유는 useRef는 처음에 실행될때 참조되지 않기때문에!
    - 화면이 나온후에 참조가 됨!
- 그렇기에 컴포넌트 함수가 끝나고 이어서 Effect가 실행되는 방법으로 하면 해결할 수 있다.

```jsx
  useEffect(() => {
    if (open) {
      dialog.current.showModal();
    } else {
      dialog.current.close();
    }
  }, []);
```

# Effect Dependencis(의존성) 이해하기

- effect 의존성은 컴포넌트 함수를 다시 실행할 수 있도록 하는 값을 말함.
- 속성과 상태에 해당하는 경우인데 useEffect 안에서 사용된다면 어떤 값이든 이를 의존성이라고 한다!
- open을 의존성으로 추가하면 Effect 함수가 다시 작동되도록 된다.

```jsx
  useEffect(() => {
    if (open) {
      dialog.current.showModal();
    } else {
      dialog.current.close();
    }
  }, [open]);
```

# useEffect의 도움으로 고칠 수 있는 다른 문제들

- 예시로 나오는 부분이 3초뒤에 모달이 자동으로 꺼지게 하려고 함.
- setTimeout 함수를 이용하면 이를 해결할 수 있음.
    - setTimeout은 두개의 인수가 필요하고 하나는 함수, 나머지 하나는 시간을 입력
- 여기서 문제가 발생함.
    - 앱 컴포넌트에 렌더링 되는 함수는 modal 컴포넌트가 감싸고 있기에 항상 렌더링 된다는 점 → 그래서 시작과 동시에 모달이실행됨
    - 이를 해결하기 위해서는 모달이 열린경우에만 실행되게 변경하면 됨.
    
    ```jsx
      const dialog = useRef();
    
      useEffect(() => {
        if (open) {
          dialog.current.showModal();
        } else {
          dialog.current.close();
        }
      }, [open]);
    
      return createPortal(
        <dialog className="modal" ref={dialog} onClose={onClose}>
          {open ? children : null}
        </dialog>,
        document.getElementById('modal')
      );
      
    
      <Modal open={modalIsOpen} onClose={handleStopRemovePlace}>
        <DeleteConfirmation
          onCancel={handleStopRemovePlace}
          onConfirm={handleRemovePlace}
        />
      </Modal>
    ```
    
    - open이 false이면 null로 해서 <DeleteConfirmation> 컴포넌트가 실행 되지 않게 함.
- 하나더 문제가 있는데
    - 모달이 열리면 동시에 타이머가 동작을 해버림
    - 그래서 삭제를 누르지 않아도 삭제가 됨. 취소를 눌러도 3초 지나면 삭제가 됨.

# useEffect의 Cleanup 함수 소개

- 이전 강의에서 문제를 해결하기 위해서 ueEffect와 cleanup을 이용함.
- 먼저 useEffect 훅을 만들고 setTimeout를 만들어놓음. → 여기까지는 똑같음
- 다만 return으로 반환을 하게 하는데, 여기서 clearTimeout 함수를 사용하여 해결함
- clearTimeout를 통해서 timer를 없애게 하면 이를 해결할 수 있음.

```jsx
  useEffect(() => {
    console.log('TIMER SET');
    const timer = setTimeout(() => {
      onConfirm();
    }, 3000);

    return () => {
      console.log('Cleaning up timer');
      clearTimeout(timer);
    };
  }, []);
```

# 객체의 문제점 & 함수 의존성

- 위 강의 마지막에 의존성을 언급하면서 아무것도 안넣었지만, onConfirm 함수를 외부에서 받아오기에 의존성에 넣어줘야한다고함.
- 함수이기에 큰 문제가 없어 보이지만 앱 컴포넌트에 있는 handleRomovePlace 함수는 앱 컴포넌트가 재생성 될때마다 함수가 새로 만들어짐.
- 그래서 재실행이 됨.
- 이는 무한 반복이 발생할 수 있음.
- 다만, 현재 코드는 모달이 꺼지면 null 처리가 되면서 반복하게 되지는 않음.
- 이를 위해 다음 시간에는 useCallback 훅을 배워보자!

# useCallback 훅

- React에 함수가 항상 재-생성되지 않도록 하기 위해 사용할 수 있는 hook이 제공
- useCallback 훅은 2개의 인자로 되어있고 하나는 함수를, 하나는 종속성 array을 넣어준다.
- useCallback이 있다면 React는 안 쪽에 있는 함수가 재-생성되지 않게 해줍니다
- 대신에, 메모리로서 내부에 저장 → 해당 컴포넌트 함수가 다시 실행될 때마다 메모리로서 저장된 그 함수를 재-사용
- 재생성이 아닌 재사용이기에 무한 반복이 일어나지 않음.
- 종속성 부분은 useEffect와 같음!
    - prop또는 state value값이 뭐든 추가해주시면 됨
- 종속성이 바뀌면 useCallback 내의 함수도 재생성이 된다는 사실!

```jsx
  const handleRemovePlace = useCallback(function handleRemovePlace() {
    setPickedPlaces((prevPickedPlaces) =>
      prevPickedPlaces.filter((place) => place.id !== selectedPlace.current)
    );
    setModalIsOpen(false);

    const storedIds = JSON.parse(localStorage.getItem('selectedPlaces')) || [];
    localStorage.setItem(
      'selectedPlaces',
      JSON.stringify(storedIds.filter((id) => id !== selectedPlace.current))
    );
  }, []);
```

# useEffect의 Cleanup 함수: 다른 예시

- 현재 3초 뒤에 삭제 되게 해놨는데 고지를 안하고 있음.
- 타이머가 만료된다면 장소가 삭제될 예정이라고 알려줘야함!
- progress 요소를 만들어서 3초뒤에 없어지는 UI를 구현함.

```jsx
  const [remainingTime, setRemainingTime] = useState(TIMER);

  useEffect(() => {
    const interval = setInterval(() => {
      console.log('INTERVAL');
      setRemainingTime((prevTime) => prevTime - 10);
    }, 10);

    return () => {
      clearInterval(interval);
    };
  }, []);
  
  <progress value={remainingTime} max={TIMER} />
```

# State(상태) 업데이트 최적화

- progress 태그를 사용하는데 **DeleteConfirmation** 컴포넌트가 재실행될 수 도 있기에 이를 방지하기 위해서 progress를 위한 컴포넌트를 만들어 따로 관리하게 한다면 최적화 할 수 있습니다.

```jsx
import { useState, useEffect } from 'react';

export default const ProgressBar = ({ timer }) => {
  const [remainingTime, setRemainingTime] = useState(timer);

  useEffect(() => {
    const interval = setInterval(() => {
      console.log('INTERVAL');
      setRemainingTime((prevTime) => prevTime - 10);
    }, 10);

    return () => {
      clearInterval(interval);
    };
  }, []);

  return <progress value={remainingTime} max={timer} />;
}
```