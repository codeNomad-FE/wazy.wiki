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

[다음으로](https://github.com/sprint15-part4-team5/codenomad/wiki/%F0%9F%90%BB-Zustand-%EA%B3%A0%EA%B8%89-%EA%B8%B0%EB%8A%A5)