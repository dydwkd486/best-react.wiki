# 모듈 소개

- 이번에는 tanstack 쿼리를 배울 예정.
  - 이전에는 리액트 쿼리라고 하던 서드파티 리액트 라이브러리
- 리액트 앱 내부에서 HTTP 요청을 간편하게 보낼 수 있음.
- Tanstack 쿼리가 무엇이고 왜 사용해야하는지를 배울 예정.
- 데이터를 가져오고 변형하는 방법을 배울 예정.
- get, post, put, delete 요청을 전송하는 방법을 배울 예정.
- 라이브러리를 구성하여 효율적으로 이용하는 방법도 배울 예정.
  - 캐시를 사용하는 방법, 캐시의 작동 원리, 캐시를 무효화하고 변경하는 방법을 살펴볼 예정.
- 낙관적 업데이트라는 개념이 무엇인지, Tanstack 쿼리에서 어떻게 구현하는지 등 다양한 내용을 배울 예정.

# 프로젝트 설정 및 개요

- 강의를 위한 세팅을 합니다.
  - tanstack 쿼리 라이브러리는 최신 버전으로 진행합니다.
  - 프로젝트가 백엔트, 프론트엔드 이렇게 2개로 구성되어있음.
  - 각자 세팅후 실행하면 됨.

# 리액트 쿼리: 소개 및 이점

- Tanstack 쿼리가 무엇일까?
  - HTTP 요청을 전송하고 프론트엔드 사용자 인터페이스를 백엔드 데이터와 동기화된 상태로 유지하는 데 이용하는 라이브러리
  - Tanstack 쿼리를 이용하면 코드가 매우 간결해지고 개발자로서 훨씬 수월하게 작업할 수 있음
  - 여러가지 고급 기능이 기본적으로 내장 되어있음.
- 이미 제공한 프로젝트는 리액트 쿼리 없이 사용가능하지만 단점이 존재
  - 많은 양의 코드를 작성해야함.
  - 상태를 모두 관리해야함.
  - HTTP 요청을 전송할 모든 컴포넌트에서 작성을 해야함. -> 이부분은 커스텀 훅을 이용하면 간소화 할 수 있음.
  - 다른 페이지로 이동후에 다시 데이터를 불러옴(캐시 기능을 사용하지 않음.) -> 할수는 있지만 세팅하려면 까다롭고 어려움.
- 이 모든 부분이 Tanstack 쿼리를 이용하면 해결 할 수 있음.

# Tanstack 쿼리를 설치하고 사용하는 방법과 유용한 이점

- 프로젝트를 세팅을 합니다.
- 처음 목표로 NewEventsSection.jsx에 있는 커스텀 상태와 useEffect 훅을 제거하는 것입니다.
  - 먼저 fetchEvents 함수를 http.js 파일에 옮깁니다.
  - setIsLoading 명령은 제거
  - fetchEvents를 비롯한 모든 함수를 외부에서 사용할 수 있게 export 처리 함.

```javascript
// http.js
export async function fetchEvents() {
  const response = await fetch("http://localhost:3000/events");

  if (!response.ok) {
    const error = new Error("An error occurred while fetching the events");
    error.code = response.status;
    error.info = await response.json();
    throw error;
  }

  const { events } = await response.json();

  return events;
}
```

- NewEventsSection 컴포넌트에 있던 다른 useEffect 훅도 제외하고 이제 Tanstack 쿼리 라이브러리를 사용해 요청을 전송해봅시다.

- react 쿼리에있는 useQuery 훅을 사용합니다.
  - 자체적으로 작동해서 HTTP 요청을 전송가능함.
  - 이벤트 데이터를 가져와서 로딩 상태에 대한 정보를 제공가능함.
  - 요청 전송 중에 발생한 오류를 알 수도 있음.
- useQuery 훅의 다양한 프로퍼티 중에 쿼리 함수를 의미하는 queryFn 프로퍼티를 이용하여 실제 요청을 전송할때 실행할 실제 코드를 정의할 수 있음.
- Tanstack 쿼리에는 HTTP 요청을 전송하는 로직이 내장돼어있지 않음.
- 다만, 요청을 관리하는 로직을 제공
  - 요청과 관련된 데이터, 발생가능한 오츄, 추적하는 역할 등
  - 그래서 요청을 전송하는 코드는 직접 작성해야함.
    - 우리는 http.js에 만들어 놓음. -> `fetch`로 만들어 봤는데 axios로도 만들 수 있음.
- useQuery는 프로미스를 반환하는 함수를 필요로 함. 꼭 요청을 할 필요는 없음.
- useQuery 훅에서 사용할 프로퍼티로 queryKey 프로퍼티가 있음.
  - 전송하는 모든 get http 요청에는 쿼리키가 존재함.
  - 내부에서 이 쿼리 키를 이용해 요청으로 생성된 데이터를 캐시 처리함.
    - 나중에 동일한 요청을 전송하면 이전 요청의 응답을 재사용할 수 있음.
  - 리액트 쿼리에서 데이터를 저장하고 재사용하는 기간을 구성할 수 있음. -> 뒤에가서 자세히 배워봅시다.
  - 이를 이용하면 이미 있는 데이터라면, 사용자에게 더 빨리 데이터를 제공할 수 있음.
  - 그래서 모든 쿼리에는 이러한 키가 필요함.
  - 키는 배열형식으로 리액트 쿼리 내부적으로 저장.
  - 유사한 배열을 사용할 때마다 리액크 쿼리는 이 배열을 확인하고, 기존 데이터를 재사용함.
- 이렇게 세팅을 하고 식별자(변수)로 받아옵니다.
- 이때 객체로 받아오는데 응답 데이터를 data로, 응답이 올때까지 isPending으로, 오류 응답을 isError로 받아옵니다.
- error 프로퍼티를 이용하여 어떤 오류가 발생했는지도 알 수 있고, refetch 프로퍼티를 이용하여 동일한 쿼리를 다시 전송할 수도있음.

```javascript
// NewEventsSection.jsx
export default function NewEventsSection() {
  const { data, isPending, isError, error } = useQuery({
    queryKey: ['events'],
    queryFn: fetchEvents,
  });

  let content;

  if (isPending) {
    content = <LoadingIndicator />;
  }

  if (isError) {
    content = (
      <ErrorBlock
        title="An error occurred"
        message={error.info?.message || 'Failed to fetch events.'}
      />
    );
  }
```

- useQuery 훅을 이용하려면 QueryClientProvider를 세팅해줘야합니다.
  - 특수 프로바이더 컴포넌트로 래핑을 해주면 됩니다.

```javascript
// App.jsx
const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <RouterProvider router={router} />
    </QueryClientProvider>
  );
}
```

- 이렇게 세팅하여 웹사이트에서 나갔다 다시 돌아오면 데이터를 HTTP 요청을 전송되는 것을 볼 수 있음.
  - 새로고침안하고 변경되는 것을 확인할 수 있는 장점이 있음.

# 쿼리 동작 이해 및 구성 - 캐시 및 만료된 데이터

- 이번에는 캐시 처리 기능을 해봅시다.
- 리액트 쿼리는 응답 데이터를 캐시 처리합니다.
  - 다른 페이지를 클릭하고 다시 현재 페이지로 돌아와보면 이벤트가 즉각적으로 표시되는 것을 알 수 있다.
  - useEffect, 커스텀 fetch 로직은 똑같이 이동을 하면 요청을 다시 보내고 값이 올때까지 기다리게 된다.
  - 그러면 데이터를 안가져 오는 것인가?
    - 그것은 아님 네트워크에서 데이터를 가져오는데 그전에 캐시에 이미 존재하는 경우에 미리 그값을 보여주고 변경된게 있으면 응답 받고 변경됨. -> 다시 캐시도 추가 되어서 관리하게 됨.
- 이러한 캐시 처리 동작을 제어할 수 있음.
  - staleTime을 쿼리에 이용하면 캐시에 데이터가 있을 경우, 업데이트된 데이터를 가져오기 위한 요청을 자체적으로 전송하기 전에 기다릴 시간을 성절하는 것.
    - 0이 기본값이고 캐시된 데이터가 있어도 일단 가져온다!
    - 5000으로 바꾸면 5초후 다시 돌아오면 다시 요청을 한다.
  - gcTime은 가비지 수집 시간을 의미
    - 데이터와 캐시를 얼마나 오랫동안 보관할지 제어
    - 5분이 기본 값으로 되어있음.

```javascript
// NewEventsSection.jsx
const { data, isPending, isError, error } = useQuery({
  queryKey: ["events"],
  queryFn: fetchEvents,
  staleTime: 5000,
  gcTime: 1000,
});
```

# 동적 쿼리 함수 및 쿼리 키

- 이번에는 검색이벤트섹션에 검색을 하고 데이터를 가져오는 부분을 useQuery를 이용하여 만들어 보자.
  - useQuery 훅을 작성하고, fetchEvents 함수를 조금 수정하여 이용할 것임
  - fetchEvents에 매개변수를 추가하여 값이 있는 경우에는 검색을 할 수 있게 세팅을 한다.

```javascript
// http.js
export async function fetchEvents(searchTerm) {
  let url = "http://localhost:3000/events";

  if (searchTerm) {
    url += "?search=" + searchTerm;
  }

  const response = await fetch(url);

  if (!response.ok) {
    const error = new Error("An error occurred while fetching the events");
    error.code = response.status;
    error.info = await response.json();
    throw error;
  }

  const { events } = await response.json();

  return events;
}
```

- FindEventSection.jsx 에서 요청을 보낼 수 있게 코드를 작성한다.
  - queryKey에 "events"를 또 사용하는데 이렇게 사용하면 다른 컴포넌트에서 다른 쿼리에도 사용하게 됨.
  - 결과가 캐시 처리 돼서 사용 가능하기 때문에 여기서도 이용이 가능함.
  - 다만, 이렇게 사용하면 안되기에 키에 객체를 전달한다.
    - 동적인 검색어로 설정함.
  - 또한 검색시 화면이 바뀌어야하기에 useState를 사용하여 값이 변경되게 함.

```javascript
// FindEventSection.jsx
const [searchTerm, setSearchTerm] = useState("");

const { data, isPending, isError, error } = useQuery({
  queryKey: ["events", { search: searchTerm }],
  queryFn: () => fetchEvents({ searchTerm }),
});

function handleSubmit(event) {
  event.preventDefault();
  setSearchTerm(searchElement.current.value);
}

let content = <p>Please enter a search term and to find events.</p>;

if (isPending) {
  content = <LoadingIndicator />;
}

if (isError) {
  content = (
    <ErrorBlock
      title="An error occurred"
      message={error.info?.message || "Failed to fetch events."}
    />
  );
}

if (data) {
  content = (
    <ul className="events-list">
      {data.map((event) => (
        <li key={event.id}>
          <EventItem event={event} />
        </li>
      ))}
    </ul>
  );
}
```

- 이렇게 했는데 결국 안됨!
- 다음 강의에 확인해 봅시다 왜 안될까요~

# 쿼리 구성 객체 및 요청 취소

- 위와 같이 보내면 객체값이 보내지는 이상한 현상이 있음.
  - 이유는 리액트 쿼리와 useQuery 훅이 정의한 쿼리 함수에 기본 데이터를 전달함.
  - 로그를 찍어서 보면 2개가 전달 되는 것을 볼 수 있음.
    - FindEventSection과 NewEventsSection 컴포넌트 이렇게 2개의 컴포넌트가 리액트 쿼리임
    - 1개는 객체가 보이고 하나는 아무것도 안보임
    - 여기서 처음에 나오는 객체가 잘못 된거임.
      - 전송할때 쿼리에 사용된 쿼리 키와 신호에 대한 정보를 제공하는 객체이기 때문.
    - 이때 보내는 객체 안에는 signal을 통해서 전송 취소를 할 수도 있음.
- fetchEvents에 객체로 받고 프로퍼티를 전달하는 형식으로 변경을 하면 된다.
- 이러면 첫번째 문제였던 로그가 undefinde라고 나오면서 이상없이 동작하는 것을 확인 할 수 있다.

```javascript
// http.js
export async function fetchEvents({ signal, searchTerm }) {
  console.log(searchTerm);
  let url = "http://localhost:3000/events";

  if (searchTerm) {
    url += "?search=" + searchTerm;
  }

  const response = await fetch(url, { signal: signal });

  if (!response.ok) {
    const error = new Error("An error occurred while fetching the events");
    error.code = response.status;
    error.info = await response.json();
    throw error;
  }

  const { events } = await response.json();

  return events;
}
```

```javascript
// FindEventSection.jsx
const { data, isPending, isError, error } = useQuery({
  queryKey: ["events", { search: searchTerm }],
  queryFn: ({ signal }) => fetchEvents({ signal, searchTerm }),
});
```

# 쿼리 활성화 및 비활성화

- 검색을 하지도 않았는데 이벤트섹션과 검색 이벤트 섹션이 둘다 벡엔드에서 호출을 하고 있습니다.
- 여기서 검색 이벤트 섹션은 나올 필요가 없기에 이 쿼리를 비활성화 시키는 것이 좋을것 같습니다.
  - enabled 라는 프로퍼티를 이용하면 됨.
- 또한 처음에는 값이 없는 경우, 안보이게 하기 위해 isPending 대신헤서 isLoading을 사용합니다.
  - isPending은 아직 데이터가 안와서 데이터가 오기를 기다리는 상태이며 비활성화 상태여도 값이 오기를 기다리고 있음. 그래서 기다리는 상태 = True
  - isLoading은 비활성화 상태여도 아직 데이터를 불러오고 있는 상태응 아니니까 = false
  - 쿼리가 활성화 되면서 불러오게 되면 그때 isLoading은 true가 됨.

```javascript
// FindEventSection.jsx

const [searchTerm, setSearchTerm] = useState();

const { data, isLoading, isError, error } = useQuery({
  queryKey: ["events", { search: searchTerm }],
  queryFn: ({ signal }) => fetchEvents({ signal, searchTerm }),
  enabled: searchTerm !== undefined,
});

let content = <p>Please enter a search term and to find events.</p>;

if (isLoading) {
  content = <LoadingIndicator />;
}
```

# mutation을 사용하여 데이터 변경

- 리액트 쿼리의 원리와 동작을 배웠는데 데이터 가져오기만 가능한것은 아님. -> 이번에는 전송을 해봅시다.
- useMutation을 이용해야지 POST 요청을 전송할수있음.
  - useQuery로 보낼수 있는데 로직을 직접 작성해야하고, 렌더링 될때 즉시 전송되기도 함.
  - handleSubmit 함수에 전송하는 등 필요할때만 요청하여 전송 되도록 할 수 있음.
- mutationFn을 이용함.useQuery에 queryFn을 사용했던 것과 같음.
- mutationKey도 존재 하는데 응답 데이터를 캐시처리하지 않기 때문에 사용안해도 됨.
- 제공해주는 createNewEvent 함수를 추가하자~
- 객체 구조를 분해해서 mutate 프로퍼티를 사용한다.
  - handleSubmit함수에 mutate에 전송을 원하는 값을 추가하여 전송한다.
- 또한 isPending 프로퍼티와 error 프로퍼티를 이용하여 오류가 발생시 화면에 보일 수 있게 구성해보자.

```javascript
// NewEvent.jsx
export default function NewEvent() {
  const navigate = useNavigate();

  const { mutate, isPending, isError, error } = useMutation({
    mutationFn: createNewEvent,
  });

  function handleSubmit(formData) {
    mutate({ event: formData });
  }

  return (
    <Modal onClose={() => navigate("../")}>
      <EventForm onSubmit={handleSubmit}>
        {isPending && "Submitting..."}
        {!isPending && (
          <>
            <Link to="../" className="button-text">
              Cancel
            </Link>
            <button type="submit" className="button">
              Create
            </button>
          </>
        )}
      </EventForm>
      {isError && (
        <ErrorBlock
          title="Failed to create event"
          message={
            error.info?.message ||
            "Failed to create event. Please check your inputs and try again later."
          }
        />
      )}
    </Modal>
  );
}
```

# 추가 데이터 가져오기 및 mutation 테스트하기

- 여기부터는 약간 반복 학습인듯.
- EventForm에 이미지를 가져오는 부분을 useQuery 훅을 이용하여 가져오게 한다.
- 사진이 보이게 만들기만 하면 된다.

```javascript
// EventForm.jsx
const { data, isPending, isError } = useQuery({
  queryKey: ["events-images"],
  queryFn: fetchSelectableImages,
});
```

- 그리고 전송하면 에러 없이 전송이 된다. 다만 성공후에 관련해서는 다음 강의때 진행할 예정이다.
