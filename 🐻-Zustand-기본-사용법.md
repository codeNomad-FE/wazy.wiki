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

[다음으로](https://github.com/sprint15-part4-team5/codenomad/wiki/%F0%9F%90%BB-Zustand-%EB%AF%B8%EB%93%A4%EC%9B%A8%EC%96%B4)