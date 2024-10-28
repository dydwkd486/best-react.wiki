# 모듈 소개

- 앞으로 복잡한 리액트를 만들게 될 것입니다.
- 더 복잡한 앱에서의 상태 관리법은 굉장히 복잡한 프로퍼티 내리꼭지같은 문제에 도달 할 수 있음!
- 컴포넌트 구정을 좀 더 자세히 들어다 보며 문제를 어떻게, 어디까지 해결할 수 있는지 볼 예정.
- 컨텍스트 API를 보면서 이게 어떤 것이고 왜 좋은것인지 배울 예정!
- 마지막으로 리듀서를 사용해서 더 복잡한 상태를 관리해 볼 예정!

# Prop Drilling 이해 & 프로젝트 개요

- 먼저 앞서서 컴포넌트를 확인
- shop과 header로 되어있음.
- 장바구니 상태 관리는 app에 두고 사용하여면 상태를 끌어올려야함.
- 필요한 컴포넌트까지 공유하면서 데이터를 넘겨줘야하는데 이를 프로퍼티 내리꽂기(prop drilling)라고 합니다.
- 하지만 실제로 대부분의 컴포넌트에서는 데이터를 직접적으로 필요하지는 않음. 그냥 아래로 보내기 위한 용
- 이럴 경우 해당 컴포넌트의 재사용이 다소 힘들어지기 때문에 문제가 될 수 있고, 컴포넌트의 속성을 받아들여 구조를 바꾼 뒤 속성을 또다시 컴포넌트로 보내주어야하기 때문에 추가적인 상용구 코드(Boilerplate)를 아주 많이 써내야하는 문제도 있다
- 이를 하나씩 해결을 해봅시다!

# Prop Drilling: 컴포넌트 구성으로 해결하기

- component composition(컴포넌트 합성)으로 해결하기!
- shop.jsx를 먼저 변경해보기로 한다. 이때 카트에 추가하는 버튼을 한층 올리기위해서 app.jsx로 올린다.
- shop이라는 컴포넌트안에 자식 형식으로 집어 넣어서 위로 올리면 된다

```jsx
  <Shop>
    {DUMMY_PRODUCTS.map((product) => (
      <li key={product.id}>
        <Product {...product} onAddToCart={handleAddItemToCart} />
      </li>
    ))}
  </Shop>
```

# 컨텍스트 API 소개

- 다른 해결방법으로는 컨텍스트 API가 있다.
- 리액트의 컨텍스트 기능은 컨텍스트를 생성하고 해당 값을 제공하는것
- 다수의 컴포넌트또는 앱 모든 컴포넌트를 묶어주는 것이다.
- 장점은 state(상태)와의 연결이 쉽다 것
- 이러면 속성을 모두 없애는 것이 가능해짐.

# 컨텍스트 소개 및 부여

- store 폴더를 만들어서 컨텍스트를 만들어보자!
- shopping-cart-context.jsx를 만들어서 관리하게 했다.

```jsx
import { createContext } from 'react';

export const CartContext = createContext({
  items: []
});
```

- 위와같이 createContext 를 통해서 추가하며 안에 초기 값으로 사용할 변수를 넣으면 된다.
- 우리는 카트에 넣은 아이템을 items의 리스트에 넣으면 되게 한다.

```jsx
  return (
    <CartContext.Provider>
      <Header
        cart={shoppingCart}
        onUpdateCartItemQuantity={handleUpdateCartItemQuantity}
      />
      <Shop>
        {DUMMY_PRODUCTS.map((product) => (
          <li key={product.id}>
            <Product {...product} onAddToCart={handleAddItemToCart} />
          </li>
        ))}
      </Shop>
    </CartContext.Provider>
  );
```

- CartContext.Provider를 작성하며 header와 shop 컴포넌트에 컨텍스트를 사용할 수 있게 해주면 준비가 끝이난다.

# 컨텍스트 소비하기

- cart.jsx에서 컨텍스트를 사용해 본다.
- useContext를 통해서 컨텍스트를 사용하는데 아래와 같이 사용한다.

```jsx
  const cartCtx = useContext(CartContext);
```

- 이를 기존에 prop로 받던 items부분을 변경해주면 된다.
- 그리고 실행해보면 처음에 안되는 것을 볼 수 있는데 Provider 컴포넌트에 필요한 값의 속성을 작성하지 않았기 때문이다.
- 이미 기본값을 설정해두었다고 하더라도 값 속성을 추가해뭐야한다.

```jsx
<CartContext.Provider value={{ items: [] }}>
...
</CartContext.Provider>
```

- 이러면 컨텍스트와 값에 접근하는 방법까지 해보았다.

# 컨텍스트와 State(상태) 연결하기

- Provider 컴포넌트에 items라는 리스트는 넣었는데 이는 값이 변하지 않는다.
- 이를 값을 변화시키면서 사용하려면? state와 연결하면 된다. 이미 만들어진 shoppingCart가 존재하기에 이를 이용하면 된다!
- 그러면 추가하는 핸들(함수)들도 똑같이 만들어서 관리하면 이를 활용할 수 있다.

```jsx
  const ctxValue = {
    items: shoppingCart.items,
    addItemToCart: handleAddItemToCart
  };

  return (
    <CartContext.Provider value={ctxValue}>
      <Header
        cart={shoppingCart}
        onUpdateCartItemQuantity={handleUpdateCartItemQuantity}
      />
      <Shop>
        {DUMMY_PRODUCTS.map((product) => (
          <li key={product.id}>
            <Product {...product} onAddToCart={handleAddItemToCart} />
          </li>
        ))}
      </Shop>
    </CartContext.Provider>
  );
}
```

- 위와 같이 이용한다면 값도 가져와서 사용하고, 함수도 가져와서 사용할 수 있다.

```jsx
import { createContext } from 'react';

export const CartContext = createContext({
  items: [],
  addItemToCart: () => {},
});
```

- store에서도 이렇게 작성하면 자동완성이 되기에 사용하기 편하다.

# 컨텍스트를 소비하는 여러가지 방법

- Consumer 컴포넌트 사용법을 알려주는데 더러운 코드 방식이니 알고만 있어요~ 해서 보고 넘어감 ㅎ

# 컨텍스트 값이 바뀌면 생기는 일

- 컨텍스트값이 바뀌면 컴포넌트의 UI가 변경되는데 이러면 컴포넌트가 재실행될 수 값에 없음.

# 컨텍스트 아웃소싱 & 분리된 제공자 컴포넌트에 State(상태) 부여

- 이제 다 컨텍스트로 바꿔보았을것인데 아직도 무거운 느낌이 든다.
- app.jsx에서 컨텍스트 기능들이 다 있기 때문에 그렇기 때문이다.
- 이를 위해서 CartContext를 만들었던 store에 하나의 Provider 컴포넌트를 만들고 관리하면 된다!

```jsx
import { createContext, useState } from 'react';

import { DUMMY_PRODUCTS } from '../dummy-products.js';

export const CartContext = createContext({
  items: [],
  addItemToCart: () => {},
  updateItemQuantity: () => {},
});

export default function CartContextProvider({children}) {
  const [shoppingCart, setShoppingCart] = useState({
    items: [],
  });

  function handleAddItemToCart(id) {
    setShoppingCart((prevShoppingCart) => {
      const updatedItems = [...prevShoppingCart.items];

      const existingCartItemIndex = updatedItems.findIndex(
        (cartItem) => cartItem.id === id
      );
      const existingCartItem = updatedItems[existingCartItemIndex];

      if (existingCartItem) {
        const updatedItem = {
          ...existingCartItem,
          quantity: existingCartItem.quantity + 1,
        };
        updatedItems[existingCartItemIndex] = updatedItem;
      } else {
        const product = DUMMY_PRODUCTS.find((product) => product.id === id);
        updatedItems.push({
          id: id,
          name: product.title,
          price: product.price,
          quantity: 1,
        });
      }

      return {
        items: updatedItems,
      };
    });
  }

  function handleUpdateCartItemQuantity(productId, amount) {
    setShoppingCart((prevShoppingCart) => {
      const updatedItems = [...prevShoppingCart.items];
      const updatedItemIndex = updatedItems.findIndex(
        (item) => item.id === productId
      );

      const updatedItem = {
        ...updatedItems[updatedItemIndex],
      };

      updatedItem.quantity += amount;

      if (updatedItem.quantity <= 0) {
        updatedItems.splice(updatedItemIndex, 1);
      } else {
        updatedItems[updatedItemIndex] = updatedItem;
      }

      return {
        items: updatedItems,
      };
    });
  }

  const ctxValue = {
    items: shoppingCart.items,
    addItemToCart: handleAddItemToCart,
    updateItemQuantity: handleUpdateCartItemQuantity,
  };

  return <CartContext.Provider value={ctxValue}>
    {children}
  </CartContext.Provider>
}
```

- CartContextProvider 함수를 통해서 app.jsx에서 불러오면 더욱 보기 좋은 코드가 된다.

```jsx
function App() {
  return (
    <CartContextProvider>
      <Header />
      <Shop>
        {DUMMY_PRODUCTS.map((product) => (
          <li key={product.id}>
            <Product {...product} />
          </li>
        ))}
      </Shop>
    </CartContextProvider>
  );
}
```

# useReducer 훅 소개

- 리듀서란?
    - 리액트 앱과 자바스크립트 프로그래밍에서의 리듀서란 대개 하나 또는 그 이상의 복잡한 값을 더 단순한 형태로 만드는 함수
- 이useReducer 훅이라는 것은 상태 관리의 목적을 가지고 하나 또는 그 이상의 값을 보다 단순하게 하나의 값으로 줄이는 것
- useReducer 훅을 사용하며, 2개의 요소를 가진 배열을 생성합니다.
    - 첫 번째 요소는 useReducer로 관리되는 상태
    - 두 번째 요소는 useState에서와 같은 상태 업데이트가 아닌 dispatch 함수 → 이걸로 action을 보냄
- 컴포넌트 함수의 밖에 만드는 이유는 앞서 만든 함수가 실행될 때마다 이 새로운 함수가 재생성되지 않도록 하기 위해서 , 앞서 만든 함수에서 정의 또는 업데이트되는 그 어떤 값에도 직접적인 액세스를 필요로 하지 않기 때문이기도 함.
- 새로 만든 함수의 useReducer 훅과 같이 2개의 요소를 받고, 상태의 값을 다시 리턴해준다.

```jsx
function shoppingCartReducer(state, action) {
  return state;
}

export default function CartContextProvider({ children }) {
  const [shoppingCartState, shoppingCartDispatch] = useReducer(
    shoppingCartReducer,
    {
      items: [],
    }
  );
  .....
}
```

# Action 보내기 & useReducer로 State(상태) 수정하기

- 이제 액션을 다루어보자!
- 2번째 요소를 도움을 받아서 액션을 내보내는 것으로 시작!
- 액션에 보통 객체를 만들고 type이나 식별자와 같은 속성을 가진 객체일때가 많음.
    - 각각의 액션을 구분할 수 있고 리듀서 내에서 다르게 처리하기 위함
- 두번째 속성으로 payload를 작성함
- 1번째 식별자로 어딜 업데이트할지 확인하고 2번째 payload로 값을 이동하는 방법임

```jsx
function shoppingCartReducer(state, action) {
  if (action.type === 'ADD_ITEM') {
    const updatedItems = [...state.items];

    const existingCartItemIndex = updatedItems.findIndex(
      (cartItem) => cartItem.id === action.payload
    );
    const existingCartItem = updatedItems[existingCartItemIndex];

    if (existingCartItem) {
      const updatedItem = {
        ...existingCartItem,
        quantity: existingCartItem.quantity + 1,
      };
      updatedItems[existingCartItemIndex] = updatedItem;
    } else {
      const product = DUMMY_PRODUCTS.find(
        (product) => product.id === action.payload
      );
      updatedItems.push({
        id: action.payload,
        name: product.title,
        price: product.price,
        quantity: 1,
      });
    }

    return {
      ...state, // not needed here because we have only one value
      items: updatedItems,
    };
  }
}
```