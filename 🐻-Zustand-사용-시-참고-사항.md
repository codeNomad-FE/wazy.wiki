### ✅ Zustand와 React Query 연동
- React Query는 서버 상태를 관리하는 도구고, Zustand는 클라이언트 전역 상태를 관리합니다.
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

- 서버에서 JSON으로 상태를 내려주고, 클라이언트에서 useEffect로 set()을 호출하거나
- 공식 예제에서는 hydrate라는 패턴을 사용한다고 합니다.

```ts
if (typeof window !== 'undefined') {
  useStore.setState(serverState) // 클라이언트에서 hydrate
}
```
> ✅ SSR 페이지에서 zustand 상태를 조정하고 싶다면 이 hydrate 로직이 필요할 수 있어.

### ✅ Slice 패턴이란?
- Zustand의 store를 여러 기능 단위(slice)로 나누고, 이를 하나의 store로 조합하는 구조입니다.

```ts
// 예: authSlice.ts
export const createAuthSlice = (set, get) => ({
  user: null,
  login: (user) => set({ user }),
  logout: () => set({ user: null }),
});

---
// store.ts
import { create } from 'zustand';
import { createAuthSlice } from './authSlice';
import { createTodoSlice } from './todoSlice';

export const useStore = create()((...a) => ({
  ...createAuthSlice(...a),
  ...createTodoSlice(...a),
}));

```


### ✅ Zustand에서 Slice 패턴을 사용하는 이유

| 이유 | 설명 |
|------|------|
| **1. 관심사의 분리**<br>(Separation of Concerns) | 인증, 할 일, 테마 등 기능별 상태를 각각의 slice로 나누어 <br>코드의 **가독성**과 **유지보수성**을 높일 수 있습니다. |
| **2. 스토어 확장성 향상** | slice를 추가하는 방식으로 기능을 확장할 수 있어, <br>store 구조가 **복잡해지지 않고 깔끔하게 유지**됩니다. |
| **3. 타입 추론에 유리**<br>(Type Inference) | slice별로 상태와 액션의 타입을 관리하면, <br>전체 store의 타입을 **정확하게 추론**할 수 있습니다. |
| **4. 코드 재사용성 증가** | 각 slice는 독립적으로 구성되므로, <br>**테스트나 다른 프로젝트에서 재사용이 용이**합니다. |
| **5. 협업 효율성 증가** | 기능 단위로 파일이 분리되어 있어 <br>**병합 충돌이 줄고 역할 분담이 명확**해집니다. |
