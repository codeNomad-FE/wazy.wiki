## 소개
- 해당 문서는 AI를 사용하면서 작성했기 때문에 만약 틀린 정보일 경우에는 말씀해주시면 수정하겠습니다!
---

## 🐻 들어가기 전 : Zustand의 Store란?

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

---

## 🐻 Zustand 기본 사용법

Zustand는 **가볍고 직관적인 상태 관리 라이브러리**로, React 앱에서 글로벌 상태를 관리할 수 있도록 도와줍니다. Redux보다 훨씬 간결한 API가 특징입니다.

### ✅ 1. 상태 스토어 만들기
```ts
// store/useCounterStore.ts
import { create } from 'zustand'

interface CounterState {
  count: number
  increase: () => void
  decrease: () => void
  reset: () => void
}

export const useCounterStore = create<CounterState>((set) => ({
  count: 0, // 초기 값 설정
  // 상태 업데이트 시 set 함수 사용
  increase: () => set((state) => ({ count: state.count + 1 })),
  decrease: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
}))
```
> 💡 create 함수 안에 상태와 메서드를 정의하는 방식으로 사용합니다. set 함수는 상태를 업데이트할 때 사용됩니다.

---

### ✅ 2. 상태 사용하기 (컴포넌트에서)
```ts
// components/Counter.tsx
'use client'

import { useCounterStore } from '@/store/useCounterStore'

export default function Counter() {
  const { count, increase, decrease, reset } = useCounterStore() // 가져와서 사용 가능

  return (
    <div>
      <h1>카운터: {count}</h1>
      <button onClick={increase}>+1</button>
      <button onClick={decrease}>-1</button>
      <button onClick={reset}>리셋</button>
    </div>
  )
}
```
> 💡 useCounterStore() 훅을 호출하면 상태와 액션을 바로 사용할 수 있습니다.

⚠️ 구조 분해 할당으로 가져올 경우에는 상태 값이 바뀔 경우 해당 상태를 가지고 있는 컴포넌트가 전체적으로 리렌더링이 될 수 있습니다.

---

### ✅ 3. 선택적 구독 (성능 최적화)
```ts
const count = useCounterStore((state) => state.count)
const increase = useCounterStore((state) => state.increase)
```

> 🔍 필요한 상태나 메서드만 선택적으로 구독하면 컴포넌트 리렌더링을 줄일 수 있습니다.

---

### 🧠 요약

| 기능 | 설명 |
| --- | --- |
| `create()` | Zustand store 생성 함수 |
| `set()` | 상태 업데이트 함수 |
| `get()` | 현재 상태 가져오기 (미사용 가능) |
| 선택적 구독 | `(state) => state.xxx` 형태로 최적화 |

---

## 🐻 Zustand 미들웨어

### ✅ 1. `persist` — 상태 로컬스토리지에 저장

> 앱을 껐다 켜도 상태 유지하고 싶을 때 사용 예) 자동 로그인, 테마 등  
> 기존 zustand의 상태는 새로 고침 시 상태가 초기화 됩니다.
```ts
// store/useUserStore.ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface UserState {
  username: string
  setUsername: (name: string) => void
}

export const useUserStore = create<UserState>()(
  persist(
    (set) => ({
      username: '',
      setUsername: (name) => set({ username: name }),
    }),
    {
      name: 'user-storage', // 스토리지에 저장 될 고유한 이름
      storage: createJSONStorage(() => sessionStorage) // 세션 스토리지 사용
    }
  )
)
```
> 📝 `persist()`는 상태를 브라우저 저장소에 자동으로 저장/복구가 가능합니다.  
→ 기본은 `localStorage`로 사용되며, 다른 웹 스토리지도 사용 가능

---

### ✅ 2. `immer` — 불변성 관리 자동화(사용 해보지 않았습니다)

> set() 내부에서 객체 직접 변경 가능 (mutate해도 안전)  
> 복잡한 객체 상태를 쉽게 다루고 싶을 때 사용 `todos[index].done = true` 같이 직접 수정하는 코드도 안전하게 처리됨  
```ts
// store/useTodoStore.ts
import { create } from 'zustand'
import { immer } from 'zustand/middleware/immer'

interface Todo {
  id: number
  text: string
  done: boolean
}

interface TodoState {
  todos: Todo[]
  toggleTodo: (id: number) => void
}

export const useTodoStore = create<TodoState>()(
  immer((set) => ({
    todos: [],
    toggleTodo: (id) =>
      set((state) => {
        const todo = state.todos.find((t) => t.id === id)
        if (todo) todo.done = !todo.done
      }),
  }))
)
```
> `immer`는 내부적으로 `produce()` 를 호출해주기 때문에 `state`를 직접 수정하듯 작성해도 상관 없다고 합니다.  
※ `produce()` 는 `immer`라는 라이브러리에 포함된 함수 입니다.

<details markdown="1">
  <summary>사용하지 않았을 경우</summary>

### ❌ immer 없이 상태 직접 수정한 경우 → 문제 발생
```ts
import { create } from 'zustand'

interface Todo {
  id: number
  text: string
  done: boolean
}

interface TodoState {
  todos: Todo[]
  toggleTodo: (id: number) => void
}

export const useTodoStore = create<TodoState>((set) => ({
  todos: [
    { id: 1, text: 'Zustand 이해하기', done: false },
    { id: 2, text: 'immer 알아보기', done: false },
  ],
  toggleTodo: (id) =>
    set((state) => {
      const todo = state.todos.find((t) => t.id === id)
      if (todo) {
        todo.done = !todo.done // ❌ 상태 직접 변경 → 리렌더링 안 됨 / 버그 발생 가능
      }
    }),
}))
```
- `todo.done = !todo.done` 은 **원본 객체를 직접 수정하는 것**이기 때문에  
- React는 상태가 바뀌었다는 걸 감지하지 못하고, 컴포넌트가 리렌더링되지 않을 수 있습니다.  
- 상태 동기화 오류가 발생할 수 있습니다.

### ✅ immer 없이도 안전하게 → 불변성 수동 관리
```ts
export const useTodoStore = create<TodoState>((set) => ({
  todos: [
    { id: 1, text: 'Zustand 이해하기', done: false },
    { id: 2, text: 'immer 알아보기', done: false },
  ],
  toggleTodo: (id) =>
    set((state) => ({
      todos: state.todos.map((todo) =>
        todo.id === id ? { ...todo, done: !todo.done } : todo
      ),
    })),
}))
```
- 상태를 새로 만든 객체로 갱신하기 때문에 불변성 유지됨  
- 리렌더링도 정상적으로 작동

❌ 단점

- 코드가 길고 복잡함  
- 중첩 구조에서는 더더욱 비효율적
  </div>
</details>



---

### ✅ 3. `devtools` — 개발자 도구와 상태 추적(사용 해보지 않았습니다)

> 개발 중 상태 흐름을 추적하고 싶을 때 사용  
> Redux DevTools로 현재 상태와 변화 이력 확인 가능  
```ts
import { create } from 'zustand'
import { devtools } from 'zustand/middleware'

interface CountState {
  count: number
  increase: () => void
}

export const useCountStore = create<CountState>()(
  devtools((set) => ({
    count: 0,
    increase: () => set((state) => ({ count: state.count + 1 })),
  }))
)
```
🔎 크롬에서 [Redux DevTools](https://chromewebstore.google.com/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd?hl=ko) 설치 필요

---

### 🧩 미들웨어 요약

| 미들웨어 | 설명 |
| --- | --- |
| `persist` | 상태를 `localStorage` 또는 `sessionStorage`에 자동 저장/복구함 |
| `immer` | 상태를 직접 수정하듯 작성해도 내부적으로 `produce()`로 불변성 자동 유지 |
| `devtools` | Redux DevTools 연동으로 상태 추적 및 디버깅 기능 제공 |

---

## 🐻 Zustand 고급 기능

### ✅ 1. `shallow` — 얕은 비교로 불필요한 리렌더링 방지(사용해보지 않았습니다)

기본적으로 Zustand는 `useStore((state) => ...)`를 통해 구독한 값이 바뀌면 리렌더링이 발생합니다.  
하지만 객체 형태를 리턴하면 참조값이 매번 바뀌어서 항상 리렌더링이 발생한다.

이를 방지하려면 `zustand/shallow`을 사용해 얕은 비교를 하도록 지정할 수 있음.

### 📌 예시
```ts
import { shallow } from 'zustand/shallow'
import { useUserStore } from '@/store/useUserStore'

const { username, age } = useUserStore(
  (state) => ({ username: state.username, age: state.age }),
  shallow // ✅ shallow equal 비교로 값이 바뀌지 않으면 리렌더링 방지
)
```

✅ 언제 써야 할까?

- 객체 형태로 여러 값을 한 번에 가져와야 할 때  
- 불필요한 렌더링을 줄이고 싶을 때

---

### ✅ 2. `subscribe` — 상태 변화 감지 (훅 외부에서도 가능) (사용해보지 않았습니다)

`subscribe()`는 Zustand store의 상태가 변경될 때 리스너 함수를 실행함.  
React 컴포넌트 외부나 효과(Effect)로 상태 감지하고 싶을 때 사용됨.

### 📌 예시
```ts
import { useUserStore } from '@/store/useUserStore'

const unsub = useUserStore.subscribe((state) => state.username, (username) => {
  console.log('유저 이름이 바뀜:', username)
})

// 나중에 정리
unsub()
```
✅ 언제 써야 할까?

- 상태가 바뀔 때마다 로그 찍기, 이벤트 발생, 외부 라이브러리와 동기화 등  
- React 컴포넌트가 아닌 위치(예: service 로직)에서 상태 감시할 때

---

### ✅ 3. `getState()` — 현재 상태 즉시 가져오기

`useStore.getState()`를 호출하면, 현재 상태 값을 가져올 수 있습니다.  
React 훅 없이도 상태를 동기적으로 즉시 접근이 가능합니다.

### 📌 예시
```ts
import { useUserStore } from '@/store/useUserStore'

const username = useUserStore.getState().username
console.log('현재 유저 이름:', username)
---

// 실제 사용 예시
authHttpClient.interceptors.request.use(
  (config) => {
    const token = useAuthStore.getState().accessToken // 현재 토큰 값을 가져옵니다.
    if (token) { // 토큰이 있을 경우
      config.headers.Authorization = `Bearer ${token}` // 헤더에 해당 토큰을 주입합니다.
    }

    return config
  },
  (error) => {
    return Promise.reject(error)
  },
)
```

✅ 언제 써야 할까?

- 훅을 사용할 수 없는 곳 (예: 외부 유틸 함수, API 요청 헤더 등)  
- 상태를 즉시 읽고 싶을 때 (비동기 호출 아님)

---

## 🧠 세 가지 비교 요약

| 기능 | 설명 | 사용 시점 | 비고 |
| --- | --- | --- | --- |
| `shallow` | 객체를 얕은 비교로 리렌더 최소화 | `useStore` 내부 | React 렌더링 최적화 |
| `subscribe` | 상태 변경 감지 (리스너 실행) | 컴포넌트 외부도 가능 | 이벤트 핸들링용 |
| `getState()` | 현재 상태 동기적으로 가져오기 | 어디서나 가능 | 현재 값 snapshot |



## 참고 사항 
### ✅ Zustand와 React Query 연동
React Query는 서버 상태를 관리하는 도구고, Zustand는 클라이언트 전역 상태를 관리합니다.
둘을 함께 쓰는 대표적인 경우는 다음과 같습니다.

- 로그인 후 받아온 사용자 정보 (/api/user)
- 대시보드 초기 데이터
- 초기 로딩 데이터를 전역으로 공유하고 싶은 경우

```ts
import { useQuery } from '@tanstack/react-query'
import { useUserStore } from '@/store/useUserStore'

const { setUser } = useUserStore()

const { data } = useQuery(['user'], fetchUser, {
  onSuccess: (user) => {
    setUser(user) // Zustand에 저장
  },
})
```
> ✅ 서버 상태를 클라이언트 전역 상태에 반영해서 여러 곳에서 쉽게 재사용 가능하게 만들 수 있습니다.
---

### ✅ 미들웨어 조합 순서 (예: devtools(persist(...)))
Zustand는 여러 미들웨어를 중첩해서 사용할 수 있는데, 사용 순서가 중요할 수 있습니다.

- 가장 안쪽: 비즈니스 로직 (set 함수)
- 그다음: persist → 상태 저장
- 그다음: immer → 불변성 유지
- 가장 바깥쪽: devtools → 상태 추적

```ts
export const useStore = create<SomeState>()(
  devtools(
    persist(
      immer((set) => ({
        ...
      })),
      { name: 'my-storage' }
    )
  )
)
```
> ⚠️ 순서가 잘못되면 상태가 저장되지 않거나 devtools에서 제대로 추적되지 않을 수 있음.
---
### ✅ SSR 대응 방식 (hydrate 등)
Zustand는 기본적으로 CSR(Client Side Rendering)에서 잘 작동하지만,
Next.js 같은 SSR 환경에서는 다음과 같은 상황을 고려해야 합니다.

1. 서버에서 초기 상태를 설정해야 할 때
2. hydration mismatch(서버와 클라이언트의 초기 상태 불일치)를 방지해야 할 때

**해결 방법으로는 여러가지 방안이 있다.**

서버에서 JSON으로 상태를 내려주고, 클라이언트에서 useEffect로 set()을 호출하거나
공식 예제에서는 hydrate라는 패턴을 사용한다고 합니다.

```ts
if (typeof window !== 'undefined') {
  useStore.setState(serverState) // 클라이언트에서 hydrate
}

// useEffect를 활용 할 경우
import { useEffect, useState } from 'react'

export function useMounted() {
  const [mounted, setMounted] = useState(false)

  useEffect(() => {
    setMounted(true)
  }, [])

  return mounted
}

// 사용
  const mounted = useMounted()
  if (!mounted) return null

```
> ✅ SSR 페이지에서 zustand 상태를 조정하고 싶다면 이 hydrate 로직이 필요할 수 있어.
