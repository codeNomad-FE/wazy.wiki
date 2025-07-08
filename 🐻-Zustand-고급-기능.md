### ✅ 1. `shallow` — 얕은 비교로 불필요한 리렌더링 방지(사용해보지 않았습니다)

기본적으로 Zustand에서 `useStore((state) => ...)` 형태로 상태를 구독하면, 선택한 값이 변경될 경우 해당 컴포넌트는 리렌더링됩니다.
하지만 객체 형태로 여러 값을 반환하는 경우, 상태가 바뀌지 않았더라도 참조값이 매번 새롭게 생성되기 때문에 리렌더링이 계속 발생할 수 있습니다.

이를 방지하려면 `zustand/shallow`을 사용해 얕은 비교(shallow comparison) 를 적용하면, 객체 내 실제 값이 바뀌지 않은 경우 리렌더링을 방지할 수 있습니다.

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

`subscribe()`는 Zustand store의 상태가 변경될 때 리스너 함수를 실행.  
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

[다음으로](https://github.com/sprint15-part4-team5/codenomad/wiki/%F0%9F%90%BB-Zustand-%EC%82%AC%EC%9A%A9-%EC%8B%9C-%EC%B0%B8%EA%B3%A0-%EC%82%AC%ED%95%AD)