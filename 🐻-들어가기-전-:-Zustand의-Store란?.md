### 🔹 정의

> Store는 React 컴포넌트 어디에서든 접근할 수 있는 전역 상태 저장소이다.

Zustand에서는 `create()` 함수를 통해 store를 만들며, 이 store에는 다음 두 가지가 포함된다.

1. **상태(state)** — 현재 값들 (예: `count`, `todos`, `user`)  
2. **업데이트 함수(actions)** — 상태를 변경하는 메서드들 (예: `increase()`, `addTodo()`)

### 🔹 왜 필요한가?

리액트에서는 기본적으로 상태를 `useState`나 `useReducer`로 관리하지만,

- 여러 컴포넌트 간에 상태를 공유하거나  
- 깊게 중첩된 컴포넌트에서 상태를 내려주는 것이 번거로울 때,

Zustand 스토어를 사용하면 전역에서 상태를 쉽게 관리하고, **props drilling 없이도 상태를 공유**할 수 있다.

💡 Zustand의 스토어 파일은 보통 `store/useXXXStore.ts` 형태로 `store` 폴더에 위치시켜 관리하는 것이 일반적인 패턴입니다.

[다음으로](https://github.com/sprint15-part4-team5/codenomad/wiki/%F0%9F%90%BB-Zustand-%EA%B8%B0%EB%B3%B8-%EC%82%AC%EC%9A%A9%EB%B2%95)