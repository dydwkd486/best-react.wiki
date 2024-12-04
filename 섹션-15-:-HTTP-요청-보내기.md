# 모듈 소개

- 현재까지 가짜 데이터로 작업을 했는데 실제로는 이렇게 하지 않습니다.
- 프로젝트를 구축할 때, 데이터를 서버 중심으로 관리하는 것이 흔한일이다.
- 전세계의 사용자가 데이터를 사용할 수 있기 때문이다.
- 이번 섹션에서는 fetch로 데이터 가져오기와 HTTP 요청 보내기를 다룰 예정
- 리액트 앱이 어떻게 중앙 서버와 데이터를 주고 받는지 배워볼예정
- 로컬의 임시 데이터를 활용하는 것으로 끝나는 것이 아닌 중앙 서버를 사용하여 앱을 구축할 예정.
    - 리액트 앱을 백엔트 서버와 데이터 베이스에 연결하는 방법과 공유된 데이터를 저장하고, 생성하고 여러 유저들에게 접속되는 방법
    - 데이터를 fetch로 어떻게 가져오고, 리액트 앱 내에서 어떻게 데이터를 다운 받고 사용하는지
    - 리액트 앱에서 서버로 데이터를 보내는지
    - 어떻게 사용자가 생성한 데이터를 저장하는지 배워보겠습니다.

# 데이터베이스 연결/해지하는 방법

- 중앙 서버, 중앙 백엔드나 데이터베이스들이 있어야합니다.
- 어떻게 중앙 데이터베이스와 주고 받을까?
- 간단하게 직접적으로 연결은 하지 않음.
    - 직접 연결하면 보안적 이슈가 있음.
- 백엔드 서버를 통해서 연결해서 데이터베이스를 확인할 예정임
- 여기서 한번 간단하게 정리
    - 데이터베이스와 소통을 해야할것은 리액트로 클라이언트 쪽 코드를 쓰는 것
    - 브라우저에서 실행되는 코드는 웹사이트의 방문자들이 전부 볼 수 있음.
    - 백엔트와 소통할때 **HTTP 요청**을 사용하고 백엔드 코드가 데이터베이스와 소통할 수 있는것! → 이러면 코드가 노출 되지 않음.
    - 이때 endpoint라고 불리는 백엔드 api를 사용하면 됨 → 특정 요청만 받는 URL
    - 그리고 백엔드는 다른 언어를 사용해도 됨!

# 초기 프로젝트 & 임시 백엔드 API

# 앱의 데이터 Fetching을 위한 준비

- 간단하게 세팅하는 방법을 알려줌.
- 데이터를 벡엔드로 부터 받아와야함.
- 하지만 데이터를 불러오는데 ms~초까지 시간이 걸림.
- 리액트 웹페이지는 즉각적으로 화면에 나오이게 첫 상태에서 바로 백엔드에서 불러온 정보를 집어넣으면 안됩니다.
- 그래서 상태의 처음은 빈 값을 넣고 불러오는것을 세팅하게 하면 됩니다.

```jsx
import Places from './Places.jsx';

export default function AvailablePlaces({ onSelectPlace }) {
  const [availablePlaces, setAvailablePlaces] = useState([]);
  
  return (
    <Places
      title="Available Places"
      places={availablePlaces}
      fallbackText="No places available."
      onSelectPlace={onSelectPlace}
    />
  );
}
```

# HTTP 요청을 보내지 않는 방법 (잘못된 이유 부가 설명)

- 우리는 fetch를 통해서 전송을 할것입니다.
- then 메소드를 이용하여 받아오게 하면서 처음에는 Json을 반환하게 하고 반환이 되었다면 이어서 then을 또 사용하여 api에 있던 places값을 넘어오게 한다.
- 그러면 값을 setAvailablePlaces를 통해서 넣을 수 있다.

```jsx
    fetch('http://localhost:3000/places')
      .then((response) => {
        return response.json();
      })
      .then((resData) => {
        setAvailablePlaces(resData.places);
      });
```

- 다만 이렇게 넣으면 값을 불러오고, 다시 세팅하고, 컴포넌트가 변경되고, 값이 불러오며 무한 반복이 발생한다!
- 이를 해결하기 위해서는 useEffect를 사용해야한다.

# useEffect로 HTTP 요청 (GET 요청) 전송하기

- 우리가 배운 useEffect를 이용하여 무한 반복을 해결 할 수 있다.

```jsx
  useEffect(() => {
    fetch('http://localhost:3000/places')
      .then((response) => {
        return response.json();
      })
      .then((resData) => {
        setAvailablePlaces(resData.places);
      });
  }, []); 
```

- 이제 값은 잘 넘어왔지만 화면에 이미지가 안나옵니다.
- 값에는 src의 이미지파일 이름만 적혀있기에 서버에 위치하는 주소를 같이 붙여서 불어와야한다.

```jsx
<img src={`http://localhost:3000/${place.image.src}`} alt={place.image.alt} />
```

- 위와 같이 작성을 하면 값의 위치한 이미지 파일을 받을 수 있게 된다.

# async / await 사용하기

- 대다수의 사람들은 비동기(async) await 구문을 선호
- 새로운 함수를 만들어서 async / await를 진행해야합니다.
- 먼저 fetchPlaces를 함수를 만들고 response 변수에 await fetch를 받습니다.
- 이어서 resData로 await response.json()를 받아옵니다.
- 이후 세팅을 해주면 됩니다.

```jsx
useEffect(() => {
	async function fetchPlace() {
		const fetchPlaces = await fetch('http://localhost:3000/places');
		const resData = await response.json();
		setAvailablePlaces(resData.places);
	}
	
	fetchPlace();
  }, []);
```

# 로딩 State(상태) 다루기

- 데이터를 받는 동안에 데이터가 없다고 나오는 것 보다는 데이터를 받는 중입니다. 라는 문구와 함께 로딩이 되는 것 처럼 코드를 작성하면 사용자 입장에서 알아보기 편하다
- 이를 위해서 코드를 작성해보자!

```jsx
export default function Places({
  title,
  places,
  fallbackText,
  onSelectPlace,
  isLoading,
  loadingText,
}) {
  console.log(places);
  return (
    <section className="places-category">
      <h2>{title}</h2>
      {isLoading && <p className="fallback-text">{loadingText}</p>}
      {!isLoading && places.length === 0 && <p className="fallback-text">{fallbackText}</p>}
      {!isLoading && places.length > 0 && (
        <ul className="places">
          {places.map((place) => (
            <li key={place.id} className="place-item">
              <button onClick={() => onSelectPlace(place)}>
                <img
                  src={`http://localhost:3000/${place.image.src}`}
                  alt={place.image.alt}
                />
                <h3>{place.title}</h3>
              </button>
            </li>
          ))}
        </ul>
      )}
    </section>
  );
}
```
- 위와 같이 isLoading 매개변수를 추가하고 false일때는 안보이지만 true일때는 로딩중이라는 것을 보여준다.

```jsx
import { useState, useEffect } from 'react';

import Places from './Places.jsx';

export default function AvailablePlaces({ onSelectPlace }) {
  const [isFetching, setIsFetching] = useState(false);
  const [availablePlaces, setAvailablePlaces] = useState([]);

  useEffect(() => {
	async function fetchPlace() {
		setIsFetching(true);
		const fetchPlaces = await fetch('http://localhost:3000/places');
		const resData = await response.json();
		setAvailablePlaces(resData.places);
		setIsFetching(false);
	}
	
	fetchPlace();
  }, []);

  return (
    <Places
      title="Available Places"
      places={availablePlaces}
      isLoading={isFetching}
      loadingText="Fetching place data..."
      fallbackText="No places available."
      onSelectPlace={onSelectPlace}
    />
  );
}
```

- fetching 관련 상태(state)를 추가한다.
- 그리고 값을 가져올때 setIsFetching(true);로 true처리하여 로딩중이라는 것을 보여준후
- setIsFetching(false)를 통해서 로딩이 끝나고 값을 출력되게 한다.

# HTTP 에러 다루기

- 다양한 경우에 에러가 발생할 수 있습니다.
- 이를 생각해서 코드를 수정할 필요가 있음.
- 이제부터 강의에서는 오류를 내보면서 코드 업데이트를 진행하게 된다.
- 먼저 서버로부터 오류가 발생하게 되었다면 try_catch 문을 통해서 오류를 잡아내게 됩니다.
- 이후 error 상태에서 setError을통해 값을 저장하고 errer 메세지가 보이게 하면 됩니다.

```jsx
import { useState, useEffect } from 'react';

import Places from './Places.jsx';
import Error from './Error.jsx';

export default function AvailablePlaces({ onSelectPlace }) {
  const [isFetching, setIsFetching] = useState(false);
  const [availablePlaces, setAvailablePlaces] = useState([]);
  const [error, setError] = useState();

  useEffect(() => {
    async function fetchPlaces() {
      setIsFetching(true);

      try {
        const response = await fetch('http://localhost:3000/places');
        const resData = await response.json();

        if (!response.ok) {
          throw new Error('Failed to fetch places');
        }

        setAvailablePlaces(resData.places);
      } catch (error) {
        setError({
          message:
            error.message || 'Could not fetch places, please try again later.',
        });
      }

      setIsFetching(false);
    }

    fetchPlaces();
  }, []);

  if (error) {
    return <Error title="An error occurred!" message={error.message} />;
  }

  return (
    <Places
      title="Available Places"
      places={availablePlaces}
      isLoading={isFetching}
      loadingText="Fetching place data..."
      fallbackText="No places available."
      onSelectPlace={onSelectPlace}
    />
  );
}
```

- 실제로 http://localhost:3000/places 값을 http://localhost:3000/placessss 이렇게 변경해서 테스트 해보면 오류가 나오는 것을 확인할 수 있습니다.

# Fetch된 데이터 변환

- 위도, 경도 정보를 불러와서 가까운 순으로 보여주기 위해서 데이터를 변환 시켜 보겠습니다.
- 기존에 작성해봤던 navigator.geolocation.getCurrentPosition 함수를 사용합니다.
```jsx
      navigator.geolocation.getCurrentPosition((position) => {
          const sortedPlaces = sortPlacesByDistance(
            places,
            position.coords.latitude,
            position.coords.longitude
          );
          setAvailablePlaces(sortedPlaces);
        });
```
- 기존과 동일하게 불러온 값을 세팅하면 되는데 추가적으로 하나를 넣어야합니다.
- 네비게이터 역시 값이 리턴이 다 되어야 세팅이 완료가 되는 거기에 이 작업 까지 끝이나고 로딩이 마무리 되게 해야합니다.
```jsx
      navigator.geolocation.getCurrentPosition((position) => {
          const sortedPlaces = sortPlacesByDistance(
            places,
            position.coords.latitude,
            position.coords.longitude
          );
          setAvailablePlaces(sortedPlaces);
          setIsFetching(false);
        });
```
- 마지막 줄에 setIsFetching(false);를 추가하면 끝이 납니다.

# 코드 추출 및 코드 구조 개선

- 코드를 정리 하기위해서 http.js를 만들어서 관리합니다.
- fetchAvailablePlaces 함수를 만들어서 불러오려고 할때 이 함 수를 불러오게 하면 조금 더 깔끔한 코드가 됩니다.

```jsx
export async function fetchAvailablePlaces() {
  const response = await fetch('http://localhost:3000/places');
  const resData = await response.json();

  if (!response.ok) {
    throw new Error('Failed to fetch places');
  }

  return resData.places;
}
```
# POST 요청으로 데이터 전송

- 이제 장소를 클릭해서 원하는 장소를 저장합시다.
- 그러려면 백엔드에 요청을 해야함!
- http.js 에 update할 수 있는 함수를 만듭니다. updateUserPlaces
- user-places에 보내야 하기에 http://localhost:3000/user-places 이렇게 작성합니다.
- update하기 위해서 PUT을 이용하여 작업합니다.
- body 속성을 추가하여 데이터를 보내는데 json 형식으로 보내기 위해서 JSON.stringify 함수를 사용합니다.
- headers를 추가하고 application/json에 정의해서 백엔드로 요청을 합니다.
- 완성이 되었다면 오류가 난 경우를 대비에서 코드를 작성해 줍니다.


```jsx
export async function updateUserPlaces(places) {
  const res = await fetch('http://localhost:3000/user-places', {
    method: 'PUT',
    body: JSON.stringify({ places: places }),
    headers: {
      'Content-Type': 'application/json',
    },
  });

  const resData = await res.json();
  if (!res.ok) throw new Error('Failed to update User Place');

  return resData.message;
}
```

```jsx
  async function handleSelectPlace(selectedPlace) {
    setUserPlaces((prevPickedPlaces) => {
      if (!prevPickedPlaces) {
        prevPickedPlaces = [];
      }
      if (prevPickedPlaces.some((place) => place.id === selectedPlace.id)) {
        return prevPickedPlaces;
      }
      return [selectedPlace, ...prevPickedPlaces];
    });

    try {
      await updateUserPlaces([selectedPlace, ...userPlaces]);
    } catch (error) {
      // ...
    }
  }
```

# 최적의 업데이트 방법

- post 요청을 했을때 오류가 나는 경우 화면에 오류가 나서 안되고 있다는 것을 보여주면 좋다.
- 그렇게 해야 최적의 업데이트라고 할 수 있다...
- 상태에 똑같이 에러를 확인할 상태를 만들고 Modal이 나올 수 있게 해준다.

```jsx
import { useRef, useState, useCallback } from 'react';

import Places from './components/Places.jsx';
import Modal from './components/Modal.jsx';
import DeleteConfirmation from './components/DeleteConfirmation.jsx';
import logoImg from './assets/logo.png';
import AvailablePlaces from './components/AvailablePlaces.jsx';
import { updateUserPlaces } from './http.js';
import Error from './components/Error.jsx';

function App() {
  const selectedPlace = useRef();

  const [userPlaces, setUserPlaces] = useState([]);
  const [errorUpdatingPlaces, setErrorUpdatingPlaces] = useState();

  const [modalIsOpen, setModalIsOpen] = useState(false);

  function handleStartRemovePlace(place) {
    setModalIsOpen(true);
    selectedPlace.current = place;
  }

  function handleStopRemovePlace() {
    setModalIsOpen(false);
  }

  async function handleSelectPlace(selectedPlace) {
    // await updateUserPlaces([selectedPlace, ...userPlaces]);

    setUserPlaces((prevPickedPlaces) => {
      if (!prevPickedPlaces) {
        prevPickedPlaces = [];
      }
      if (prevPickedPlaces.some((place) => place.id === selectedPlace.id)) {
        return prevPickedPlaces;
      }
      return [selectedPlace, ...prevPickedPlaces];
    });

    try {
      await updateUserPlaces([selectedPlace, ...userPlaces]);
    } catch (error) {
      setUserPlaces(userPlaces);
      setErrorUpdatingPlaces({
        message: error.message || 'Failed to update places.',
      });
    }
  }

  const handleRemovePlace = useCallback(async function handleRemovePlace() {
    setUserPlaces((prevPickedPlaces) =>
      prevPickedPlaces.filter((place) => place.id !== selectedPlace.current.id)
    );

    setModalIsOpen(false);
  }, []);

  function handleError() {
    setErrorUpdatingPlaces(null);
  }

  return (
    <>
      <Modal open={errorUpdatingPlaces} onClose={handleError}>
        {errorUpdatingPlaces && (
          <Error
            title="An error occurred!"
            message={errorUpdatingPlaces.message}
            onConfirm={handleError}
          />
        )}
      </Modal>

      <Modal open={modalIsOpen} onClose={handleStopRemovePlace}>
        <DeleteConfirmation
          onCancel={handleStopRemovePlace}
          onConfirm={handleRemovePlace}
        />
      </Modal>

      <header>
        <img src={logoImg} alt="Stylized globe" />
        <h1>PlacePicker</h1>
        <p>
          Create your personal collection of places you would like to visit or
          you have visited.
        </p>
      </header>
      <main>
        <Places
          title="I'd like to visit ..."
          fallbackText="Select the places you would like to visit below."
          places={userPlaces}
          onSelectPlace={handleStartRemovePlace}
        />

        <AvailablePlaces onSelectPlace={handleSelectPlace} />
      </main>
    </>
  );
}

export default App;

```

# 데이터 삭제 (DELETE HTTP 요청)

- 삭제도 결국 반복학습..
- filter를 통해서 선택한 값을 제외하고 남기는 형식으로 코드를 구현!
- 이후 에러도 생각해서 코드를 구현하면 끝!


```jsx
  const handleRemovePlace = useCallback(
    async function handleRemovePlace() {
      setUserPlaces((prevPickedPlaces) =>
        prevPickedPlaces.filter(
          (place) => place.id !== selectedPlace.current.id
        )
      );

      try {
        await updateUserPlaces(
          userPlaces.filter((place) => place.id !== selectedPlace.current.id)
        );
      } catch (error) {
        setUserPlaces(userPlaces);
        setErrorUpdatingPlaces({
          message: error.message || 'Failed to delete place.',
        });
      }

      setModalIsOpen(false);
    },
    [userPlaces]
  );
```