# 202230124 이동교

## 11월 25일 (수)

# 강의 내용 정리

### 페이지 77 — 3-7. 환경 변수 노출 예방
- Next.js는 server-only 및 client-only 모듈 import를 내부적으로 처리하여, 모듈이 잘못된 환경에서 사용될 경우 더 명확한 오류 메시지를 제공합니다.
- PM에서 제공하는 관련 패키지의 내용은 Next.js에서 사용되지 않습니다.
- 또한 Next.js는 noUncheckedSideEffectImports 옵션이 활성화된 TypeScript 환경을 위해서, server-only 및 client-only에 대한 자체 타입 선언을 제공합니다.
1. 데이터 가져오기 (Fetching Data)
슬라이드 3 — 1-1. 서버 컴포넌트
1-1. 서버 컴포넌트
서버 컴포넌트에서 데이터를 fetch하는 방법은 두 가지가 있습니다.
1. fetch API
2. ORM 또는 데이터베이스
1. fetch API 사용
데이터를 가져오려면 fetch API를 사용하여 컴포넌트를 비동기식 함수로 변환하고 다음 fetch의 호출을 기다립니다. 예를 들어:
~~~tsx
// app/blog/page.tsx

export default async function Page() {
  const data = await fetch("https://api.vercel.app/blog");
  const posts = await data.json();

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  );
}
~~~

### 슬라이드 4 — 1. 데이터 가져오기 (Fetching Data)
알아두면 좋은 정보
- fetch 응답은 기본적으로 캐싱되지 않습니다.
- 그러나 Next.js는 라우팅 페이지를 미리 렌더링하고, 성능 향상을 위해 출력은 캐싱됩니다.
- 동적 렌더링을 사용하려면 { cache: 'no-store' } 옵션을 사용합니다. 
- 개발 중에는 가시성과 디버깅을 개선하기 위해 fetch 호출을 기록할 수 있습니다. 
뒤에서 자세히 살펴보겠지만 Next.js 15.1 이후부터 서버 컴포넌트에서 await 없이 fetch를 사용하게 되었습니다.

### 슬라이드 6 — 1-2. 클라이언트 컴포넌트
### 1-2. 클라이언트 컴포넌트
클라이언트 컴포넌트에서 데이터를 fetch하는 방법은 두 가지가 있습니다.
1. React의 use Hook
2. SWR 또는 React 쿼리와 같은 통신 라이브러리
1. use Hook을 사용한 스트리밍 데이터
- React의 use Hook을 사용하여 서버에서 클라이언트로 데이터를 스트리밍합니다.
- 서버 컴포넌트에서 데이터를 먼저 fetch하고, 그 결과(promise)를 클라이언트 컴포넌트에 prop으로 전달합니다.
- 서버 컴포넌트는 async가 가능하기 때문에 await fetch()도 사용 가능합니다.
- 하지만 클라이언트 컴포넌트에서는 async가 불가능하기 때문에 직접 fetch가 불가능합니다. (렌더링 중 fetch 금지)
- 이런 이유 때문에 서버에서 fetch한 결과를 prop으로 넘기고, 클라이언트에서는 use(promise)를 써서 데이터를 가져옵니다.

## 페이지 73 — 환경 변수 노출 예방

JavaScript 모듈은 서버 및 클라이언트 컴포넌트에서 함께 사용될 수 있습니다. 따라서 서버 전용 코드가 클라이언트로 포함되지 않도록 주의해야 합니다.

예를 들어 다음 코드에는 API 키가 포함되어 있습니다.

```ts
// lib/data.ts
export async function getData() {
  const res = await fetch("https://external-service.com/data", {
    headers: {
      authorization: process.env.API_KEY,
    },
  });

  return res.json();
}

## 11월 18일 (수) 

## 3-6. 외부(서드 파티) Component

### [ 라이브러리 작성자를 위한 조언 ]

- component 라이브러리를 빌드하는 경우, client 전용 기능에 의존하는 진입점에 `"use client"` 지시문을 추가합니다.

- 이렇게 하면 사용자가 래퍼를 만들 필요 없이 component를 server component로 가져올 수 있습니다.

- 일부 번들러는 `"use client"` 지시어를 제거할 수 있습니다.

- React Wrap Balancer 및 Vercel Analytics 저장소에서 `"use client"` 지시어를 포함하도록 esbuild를 구성하는 방법의 예를 확인할 수 있습니다.

## 3-7. 환경 변수 노출 예방

- JavaScript 모듈은 server 및 client component 모듈 간에 공유될 수 있습니다.

- 이 말의 의미는 실수로 server 전용 코드를 client로 가져올 수도 있습니다.

- 예를 들어 다음 함수를 살펴보겠습니다.

### 예제 코드

파일: `lib/data.ts`

\```typescript
export async function getData() {
  const res = await fetch('https://external-service.com/data', {
    headers: {
      authorization: process.env.API_KEY,
    },
  })

  return res.json()
}
\```

## 3-7. 환경 변수 노출 예방

- Next.js는 server-only 및 client-only 모듈 import를 내부적으로 처리하여, 모듈이 잘못된 환경에서 사용될 경우 더 명확한 오류 메시지를 제공합니다.

- npm에서 제공하는 관련 패키지의 내용은 Next.js에서 사용되지 않습니다.

- 또한 Next.js는 `noUncheckedSideEffectImports` 옵션이 활성화된 TypeScript 환경을 위해서, server-only 및 client-only에 대한 자체 타입 선언을 제공합니다.

# 1. Fetching Data (데이터 가져오기)

## 1-1. 서버 컴포넌트

서버 컴포넌트에서 데이터를 fetch하는 방법은 두 가지가 있습니다.

1. fetch API
2. ORM 또는 데이터베이스

### [ 1. fetch API 사용 ]

- 데이터를 가져오려면 fetch API를 사용하여 컴포넌트를 비동기식 함수로 변환한 다음 fetch의 호출을 기다립니다.

- 예를 들어:

### 예제 코드

파일: `app/blog/page.tsx`

\```tsx
export default async function Page() {
  const data = await fetch('https://api.vercel.app/blog')
  const posts = await data.json()

  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>{post.title}</li>
      ))}
    </ul>
  )
}
\```

# 1. 데이터 가져오기 (Fetching Data)

## 1-2. 클라이언트 컴포넌트

클라이언트 컴포넌트에서 데이터를 fetch하는 방법은 두 가지가 있습니다.

1. React의 use Hook
2. SWR 또는 React 쿼리와 같은 통신 라이브러리

### [ 1. use Hook을 사용한 스트리밍 데이터 ]

- React의 use Hook을 사용하여 서버에서 클라이언트로 데이터를 스트리밍합니다.

- 서버 컴포넌트에서 데이터를 먼저 fetch하고, 그 결과(promise)를 클라이언트 컴포넌트에 prop으로 전달합니다.

- 서버 컴포넌트는 async가 가능하기 때문에 await fetch()도 사용 가능합니다.

- 하지만 클라이언트 컴포넌트에서는 async가 불가능하기 때문에 직접 fetch가 불가능합니다. (렌더링 중 fetch 금지)

- 이런 이유 때문에 서버에서 fetch한 결과를 prop으로 넘기고, 클라이언트에서는 use(promise)를 써서 데이터를 가져옵니다.




## 11월 11일 (수) 

### 1. Context 생성 (theme-provider.tsx)

# Context Provider의 실행 과정 리뷰

## 1. Context 생성 (theme-provider.tsx)

- `createContext(...)`로 Context 객체를 만듭니다.
  - 초기값(default value)은 Provider가 없을 때 사용할 fallback 값입니다.
  - 여기서는 `theme: 'light'`, `toggleTheme: () => {}`를 사용합니다.

- 이 파일 내부에서 ThemeProvider 컴포넌트를 정의합니다.
  - `useState`로 theme 상태를 관리합니다. (예: `'light' | 'dark'`)
  - `toggleTheme` 함수는 `setTheme`을 호출해 상태를 변경합니다.
  - `useEffect`로 상태 변경 시 `document.documentElement.dataset.theme`에 값을 기록합니다.
    - 전역 스타일 적용 용도
  - `ThemeContext.Provider`에 `value={{ theme, toggleTheme }}`를 넣고 children을 감싸 줍니다.

### 요약
상태(state)와 상태를 바꾸는 함수(toggle)를 만든 뒤 Provider의 value로 내려줍니다. 상태는 Provider 내부에 보관됩니다.

### 2. Context Provider 실행 순서

# Context Provider 순서도 형식으로 정리

## 8. 부수효과 실행 (useEffect)

- theme 변경으로 ThemeProvider의 useEffect가 실행되어 `document.documentElement.dataset.theme = theme`로 설정합니다.
- 파일: `theme-provider.tsx` (useEffect)

## 9. 리렌더링 전파

- state 변경으로 Provider와 그 하위 Consumer들이 최신 value를 받아 리렌더링됩니다.
- ThemeStatus는 새로운 theme 값을 받아 UI(아이콘/텍스트)를 갱신합니다.

## 10. 결과: 레이아웃/스타일 반영

- data-theme 속성 변경을 바탕으로 CSS(`[data-theme="dark"]` 등)가 적용되면 실제 시각적 테마 변경이 화면에 반영됩니다.
- 파일: 전역 CSS 또는 별도 스타일 파일

### 3. 외부(서드 파티) Component - Client Component 내부 사용

# 3-6. 외부(서드 파티) Component

> 실습은 뒤에서 합니다. 여기서는 이론에만 집중해 주세요.

- Client 전용 기능에 의존하는 외부 Component를 사용하는 경우, 해당 Component를 Client Component에 래핑하여 예상대로 작동하는지 확인할 수 있습니다.

- 예를 들어, `<Carousel />`은 `acme-carousel` 패키지에서 가져올 수 있습니다.

- 이 Component는 `useState`를 사용하지만 `"use client"` 지시문은 없습니다.

### 그렇다면 "use client" 지시문 없이 어떻게 사용할 수 있을까요?

Client Component 내부에서 `<Carousel />`을 사용하면 예상대로 작동합니다.

### 코드 예시 (app/gallery.tsx)

```tsx
'use client'

import { useState } from 'react'
import { Carousel } from 'acme-carousel'

export default function Gallery() {
  const [isOpen, setIsOpen] = useState(false)

  return (
    <div>
      <button onClick={() => setIsOpen(true)}>View pictures</button>
      {/* Works, since Carousel is used within a Client Component */}
      {isOpen && <Carousel />}
    </div>
  )
}
```

### 4. 외부(서드 파티) Component - Client Component로 래핑

# 3-6. 외부(서드 파티) Component

## Server Component에서 외부 Component 사용하기

- 그러나 Server Component 내에서 직접 사용하려고 하면 오류가 발생합니다.

- 이는 Next.js가 `<Carousel />`이 Client 전용 기능을 사용하고 있다는 것을 알지 못하기 때문입니다.

- 이 문제를 해결하려면 Client 전용 기능에 의존하는 외부 Component를 자체 Client Component로 래핑할 수 있습니다.

### 코드 예시 (app/carousel.tsx)

```tsx
'use client'

import { Carousel } from 'acme-carousel'

export default Carousel
```

- 이제 Server Component 내에서 `<Carousel />`을 직접 사용할 수 있습니다.

### 코드 예시 (app/page.tsx)

```tsx
import Carousel from './carousel'

export default function Page() {
  return (
    <div>
      <p>View pictures</p>
      {/* Works, since Carousel is a Client Component */}
      <Carousel />
    </div>
  )
}
```


## 11월 04 (수) 


## 3-3. Server에서 Client Component로 데이터 전달

다른 방법으로는 `use` Hook을 사용하여 Server Component에서 Client Component로 데이터를 스트리밍할 수도 있습니다.

예제는 `Fetching Data`에서 소개합니다.

### 💡 알아두면 좋은 정보

Client Component에 전달되는 Props는 React로 **직렬화(Serialization)** 가 가능해야 합니다.

### 직렬화(Serialization)란 무엇인가?

- 일반적으로 메모리에 있는 복잡한 데이터를 바이트의 연속 형태로 변환하는 과정을 말합니다.
- 즉, 자바스크립트의 객체나 배열처럼 구조가 있는 데이터를 파일로 저장하거나 네트워크로 전송하기 쉽게 만드는 과정입니다.
- React나 Next.js 같은 프레임워크는 컴포넌트의 상태나 트리 구조를 서버에서 직렬화하여 클라이언트로 전송하고, 클라이언트에서 역직렬화하는 과정을 수행합니다.


## Server 및 Client Component Interleaving 실습

### 실습 전 개념 정리

클라이언트 컴포넌트가 껍데기 역할을 하고, 서버 컴포넌트가 그 안의 내용(`children`)으로 들어오는 구조(패턴)를 설명합니다.

### Next.js의 기본 동작

- **Server Component**
  - 서버에서 렌더링됩니다.
  - 데이터 패칭이 가능합니다.

- **Client Component**
  - 브라우저에서 상호작용할 수 있습니다.
  - `useState`, `useEffect`, 이벤트 핸들러 등을 사용할 수 있습니다.

### 컴포넌트 배치 규칙

서버 컴포넌트 안에는 클라이언트 컴포넌트를 넣을 수 있지만, 그 반대는 직접적으로 불가능합니다.

### 💡 Interleaving이란?

클라이언트 컴포넌트 안에 생성한 `children` 슬롯에 서버 컴포넌트를 끼워 넣는 방식으로 둘을 섞어서 사용하는 아이디어입니다.

서버 컴포넌트에서 클라이언트 컴포넌트로 서버 컴포넌트를 `children`이나 다른 React 노드 Props로 전달할 수 있습니다.


## Context란 무엇인가?

### Context의 주요 특징

#### 1. 전역 상태 관리

- Context를 사용하면 애플리케이션의 여러 컴포넌트에서 공유해야 하는 데이터를 중앙 집중적으로 관리할 수 있습니다.
- 예: 사용자 정보, 테마 설정 등

#### 2. Props Drilling 문제 해결

- 컴포넌트 트리가 깊어질수록 Props를 계속 전달해야 하는 번거로움을 줄여줍니다.
- Context를 사용하면 필요한 컴포넌트에서 바로 데이터를 가져올 수 있으므로 코드의 가독성을 높이고 유지보수를 용이하게 합니다.

#### 3. React 컴포넌트에서 사용

- Context는 React에서 제공하는 기능입니다.
- Next.js에서도 React 컴포넌트를 사용하여 구현할 수 있습니다.


## Context란 무엇인가?

### Next.js에서 Context 사용 시 고려사항

#### 1. 클라이언트 컴포넌트

Next.js 13부터 App Router 환경에서 클라이언트 컴포넌트 내에 Context를 사용할 수 있습니다.

#### 2. 서버 컴포넌트

서버 컴포넌트에서는 직접 React Context를 생성하거나 사용할 수 없습니다.

하지만 클라이언트 컴포넌트로 데이터를 전달하여 간접적으로 사용할 수 있습니다.

#### 3. 성능

Context를 과도하게 사용하면 렌더링 성능에 영향을 줄 수 있으므로 필요한 경우에만 신중하게 사용해야 합니다.


## Context란 무엇인가?

### Context 사용 예제

`MyContext`는 Context 객체를 나타내고, `MyContext.Provider`는 `MyComponent`에 데이터를 제공합니다.

`useContext(MyContext)`를 통해 `MyComponent`는 `"Hello from Context"` 값을 가져와 렌더링합니다.

### 1. Context 생성 및 사용

```jsx
import React, { createContext, useContext } from 'react';

// Context 생성
const MyContext = createContext();

function MyComponent() {
  const value = useContext(MyContext);

  return <div>{value}</div>;
}
```

### 2. Provider를 통한 데이터 전달

```jsx
function App() {
  return (
    <MyContext.Provider value="Hello from Context">
      <MyComponent />
    </MyContext.Provider>
  );
}
```

### 실행 결과

```text
Hello from Context
```

**동작 원리**

1. `createContext()`로 Context를 생성합니다.
2. `Provider`에서 공유할 값을 설정합니다.
3. `useContext()`로 해당 값을 가져옵니다.
4. 가져온 값을 화면에 렌더링합니다.


## Context란 무엇인가?

## 3-5. Context Provider (컨텍스트 제공자)

- React Context는 일반적으로 아래 테마처럼 전역 상태를 공유하는 데 사용됩니다.
- 그러나 Server Component에서는 React Context를 직접 사용할 수 없습니다.
- Context를 사용하려면 `children`을 허용하는 Client Component로 만들어야 합니다.

### ThemeProvider 예제

**파일명:** `app/theme-provider.tsx`

```tsx
'use client'

import { createContext } from 'react'

export const ThemeContext = createContext({})

export default function ThemeProvider({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <ThemeContext.Provider value="dark">
      {children}
    </ThemeContext.Provider>
  )
}
```

### 코드 설명

- `'use client'`: 클라이언트 컴포넌트임을 선언합니다.
- `createContext()`: Context 객체를 생성합니다.
- `ThemeContext.Provider`: 하위 컴포넌트에 데이터를 제공합니다.
- `value="dark"`: 공유할 테마 값을 설정합니다.
- `{children}`: Provider 내부에 포함된 하위 컴포넌트를 렌더링합니다.

> **참고:** 이미지의 예제는 Context 기본값으로 `{}`를 사용하지만 Provider에서는 문자열을 전달합니다. TypeScript에서는 타입 오류가 발생할 수 있으므로 실제 구현 시 `createContext('light')`처럼 문자열 타입으로 맞추는 것이 좋습니다.


## 3-5. Context Provider (컨텍스트 제공자)

### 💡 알아두면 좋은 정보

- Provider 컴포넌트를 트리에서 가능한 한 깊숙이 렌더링해야 합니다.

- `ThemeProvider`가 전체 `<html>` 문서 대신 `{children}`만 래핑하는 방식을 주목하세요.

- 이렇게 하면 Next.js가 Server Component의 정적 부분을 더 쉽게 최적화할 수 있습니다.

### 핵심 정리

1. Context는 여러 컴포넌트에서 데이터를 공유할 때 사용합니다.
2. Server Component에서는 React Context를 직접 사용할 수 없습니다.
3. Context Provider는 Client Component로 선언해야 합니다.
4. Provider를 통해 하위 Client Component에 데이터를 전달할 수 있습니다.
5. Provider는 필요한 컴포넌트 범위에만 적용하는 것이 좋습니다.



## 10월 28 (수)

### Counter 컴포넌트의 사용 목적

Counter 컴포넌트를 작성하는 이유는 사용할 목적이 있기 때문입니다. 대표적인 컴포넌트의 사용 목적은 다음과 같습니다.

- 다른 컴포넌트의 완성을 위해 사용합니다.
- 라우팅 페이지의 렌더링을 위해 사용합니다.

### 실습 2. Counter 페이지 만들기

라우팅 페이지를 만들고, `Counter` 컴포넌트를 호출할 수 있도록 작성합니다.


**`src/app/layout.tsx`**

```tsx
import Link from "next/link";

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="en">
      <body>
        <header>
          <p>=== Root Layout Header ===</p>
          <nav>
            <Link href="/">Home</Link> |{" "}
            <Link href="/counter">Counter</Link>
            <br />
            <br />
            Slug Page Menu :&nbsp;
            <Link href="/nextjs">nextjs</Link>&nbsp;|&nbsp;
            <Link href="/routing">routing</Link>&nbsp;|&nbsp;
            <Link href="/ssr-ssg">ssr-ssg</Link>&nbsp;|&nbsp;
            <Link href="/dynamic-routes">dynamic-routes</Link>
          </nav>
        </header>
        <main>{children}</main>
        <footer>=== Root Layout Footer ===</footer>
      </body>
    </html>
  );
}
```

## 3-2. JS 번들 크기 줄이기

클라이언트 JavaScript 번들의 크기를 줄이려면 UI의 큰 부분을 Client Component로 지정하는 대신, 상호작용이 필요한 특정 컴포넌트에 `"use client"`를 추가합니다.

예를 들어, `Layout` 컴포넌트는 로고와 탐색 링크 같은 정적 요소가 대부분이지만 대화형 검색창도 포함하고 있습니다.

- `Search`는 상호작용이 필요하므로 Client Component로 작성합니다.
- 나머지 레이아웃은 Server Component로 유지할 수 있습니다.

> **나머지 레이아웃은 Server Component로 유지합니다.**

### Server Component와 Client Component 조합하기

`Search`는 사용자와의 상호작용이 바로 이루어질 가능성이 있으므로 Client Component로 사용합니다. 슬라이드에서는 `Logo`를 이미지 등 용량이 큰 요소를 포함하는 예로 설명하며, Server Component로 사용하는 것을 권장합니다.

**`app/layout.tsx`**

```tsx
// Client Component
import Search from "./search";
// Server Component
import Logo from "./logo";

// Layout is a Server Component by default
export default function Layout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <>
      <nav>
        <Logo />
        <Search />
      </nav>
      <main>{children}</main>
    </>
  );
}
```

**`app/ui/search.tsx`**

```tsx
"use client";

export default function Search() {
  // ...
}
```

> 이미지 원문에서 `Search`의 import 경로는 `./search`이고 파일 표기는 `app/ui/search.tsx`입니다. 실제 파일이 `app/ui/search.tsx`에 있다면 import 경로를 `./ui/search`로 맞춥니다.

## 3-3. Server Component에서 Client Component로 데이터 전달

`props`를 사용하여 Server Component에서 Client Component로 데이터를 전달할 수 있습니다.

앞에서 작성한 `PostPage`(` /[id]/page.tsx`) Server Component에서는 Client Component인 `LikeButton`에 `likes`를 props로 전달합니다.

### 서버에서 데이터를 조회하여 props로 전달하기

**`app/[id]/page.tsx`**

```tsx
import LikeButton from "@/app/ui/like-button";
import { getPost } from "@/lib/data";

export default async function Page({
  params,
}: {
  params: { id: string };
}) {
  const post = await getPost(params.id);

  return <LikeButton likes={post.likes} />;
}
```

### Client Component에서 props 받기

**`app/ui/like-button.tsx`**

```tsx
"use client";

export default function LikeButton({ likes }: { likes: number }) {
  // ...
}
```

### 기존 PostPage에서 사용한 부분

```tsx
return (
  <div>
    <main>
      <h1>{post.title}</h1>
      {/* ... */}
      <LikeButton likes={post.likes} />
    </main>
  </div>
);
```


## 10월 14일 (수)

### 문서의 코드는 `/app/ui/counter.tsx`를 작성했지만, `src` 디렉토리를 사용하는 경우는 다음과 같이 관리하는 것이 일반적입니다.

- `src/app/` 아래에는 라우팅 페이지만 작성하고 관리합니다.
- 기타 사용자 정의 component나 library는 `src/` 아래에 작성하고 관리합니다.

### [실습1] 따라서 이번 실습 코드는 `src/components` 디렉토리를 만들고 Counter 컴포넌트를 작성합니다.

```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>{count} likes</p>
      <button onClick={() => setCount(count + 1)}>Click me</button>
    </div>
  );
}
```

```tsx
import Link from "next/link";

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="en">
      <body>
        <header>
          <p>=== Root Layout Header ===</p>
          <nav>
            <Link href="/">Home</Link> | <Link href="/counter">Counter</Link>
            <br />
            <br />
            Slug Page Menu :&nbsp;
            <Link href="/nextjs">nextjs</Link>&nbsp;|&nbsp;
            <Link href="/routing">routing</Link>&nbsp;|&nbsp;
            <Link href="/ssr-ssg">ssr-sge</Link>&nbsp;|&nbsp;
            <Link href="/dynamic-routes">dynamic-routes</Link>
          </nav>
        </header>
        <main>{children}</main>
        <footer>=== Root Layout Footer ===</footer>
      </body>
    </html>
  );
}
```

## 3-2. JS bundle 크기 줄이기

- client JavaScript 번들의 크기를 줄이려면 UI의 큰 부분을 client component로 표시하는 대신 특정 대화형 component에 "use client"를 추가합니다.

- **예를 들어**, 다음 예제의 `<Layout>` component는 로고와 탐색 링크와 같은 정적 요소가 대부분이지만 대화형 검색창이 포함되어 있습니다.

- `<Search />`는 대화형이기 때문에 client component가 되어야 하지만, 나머지 layout은 server component로 유지될 수 있습니다.

  **# 나머지 layout은 server component로 유지해야 합니다!**

```tsx
// Client Component
import Search from "./search";
// Server Component
import Logo from "./logo";

// Layout is a Server Component by default
export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <>
      <nav>
        <Logo />
        <Search />
      </nav>
      <main>{children}</main>
    </>
  );
}
```

```tsx
"use client";

export default function Search() {
  // ...
}
```


## 10월 7일 (수)

## Next.js 개념 및 최적화 슬라이드 정리

## 1. generateStaticParams를 사용하는 경우 실습

- **동적 라우트 탐색**: 빌드 시점에 Next.js가 `app/blog3/[slug]/page.tsx` 같은 동적 라우트를 찾으면 `generateStaticParams()`를 실행합니다.
- **반환 값 형태**: `generateStaticParams()`가 반환하는 값은 다음과 같은 배열 구조 형태입니다.

```js
[
  { "slug": "hello" },
  { "slug": "world" },
  { "slug": "nextjs" }
]
```

- **정적 HTML 생성 과정**: 각 `params`에 대해 `page.tsx`를 실행하여 정적 HTML을 생성합니다.
  - `params = { slug: "hello" }` → `/blog/hello/index.html`
  - `params = { slug: "world" }` → `/blog/world/index.html`
  - `params = { slug: "nextjs" }` → `/blog/nextjs/index.html`

### 📌 정리

- `generateStaticParams()` 자체는 slug 배열만 반환합니다.
- Next.js 빌드 프로세스가 이 배열을 순회하며 각 slug에 대해 `page.tsx`를 실행하여 정적 HTML을 생성합니다.
- `map` 함수는 HTML을 작성해야 할 리스트를 Next.js에게 전달하는 역할을 합니다.

## 2. generateStaticParams가 없는 경우와 있는 경우 비교

**generateStaticParams가 없는 경우**

- Next.js는 slug 값을 빌드 타임에는 모르는 상태입니다.
- 따라서 slug 페이지에 접속하면 Next.js가 서버에서 요청할 때마다 해당 페이지를 동적으로 렌더링하며, 빌드의 결과물로 HTML 파일은 생성되지 않습니다.

**generateStaticParams가 있는 경우**

- Next.js에 빌드 타임에 생성할 slug 목록을 알려줄 수 있습니다.
- 이 경우에는 지정한 slug에 대해서는 정적 HTML + JSON이 빌드 타임에 생성되어, 최초 접근 시 SSR 필요 없이 미리 만들어진 페이지를 제공합니다.

### 📊 비교표

| 항목 | generateStaticParams 없음 | generateStaticParams 있음 |
| --- | --- | --- |
| 페이지 생성 시점 | 요청 시 서버에서 생성 (SSR/ISR) | 빌드 타임에 생성 (SSG) |
| 초기 로딩 속도 | 서버 렌더링 필요 → 상대적으로 느림 | 정적 HTML 제공 → 매우 빠름 |
| SEO | 가능하긴 함, 하지만 요청 시 생성 | 매우 유리 (검색엔진 즉시 HTML 크롤링 가능) |
| 유연성 | slug를 무한정 지원 가능 (DB 조회 등) | slug를 미리 알아야 함 (동적 slug는 제한적) |

## 3. await이 없어도 async를 붙여 두는 이유

Next.js 13+의 App Router에서 `page.tsx` 같은 Server Component는 비동기 렌더링을 전제로 하고 있습니다. 즉, `page.tsx` 안에서 데이터를 fetch하는 경우가 많기 때문에 `async`를 기본으로 붙여도 전혀 문제가 없습니다.

- **일관성 유지**
  - 같은 프로젝트 안에서 어떤 페이지는 `async`, 어떤 페이지는 일반 function이면 혼란스러울 수 있습니다.
  - Next.js 공식 문서도 대부분 `async function`으로 예시를 작성합니다.
- **확장성**
  - 지금은 더미 데이터(`posts.find(...)`)를 쓰지만, 나중에 DB나 API에서 데이터를 가져올 때 `await fetch(...)` 같은 코드가 들어갈 수 있기 때문에 미리 `async`를 붙여 두면 수정할 필요가 없습니다.
- **React Server Component 호환성**
  - Server Component는 Promise를 반환할 수 있어야 하고, Next.js는 내부적으로 async 함수 패턴에 맞춰 최적화된 렌더링 파이프라인을 갖고 있어서 `async`가 붙어 있어도 불필요한 오버헤드가 거의 없습니다.

## 4. 느린 네트워크 (Slow Network)

네트워크가 느리거나 불안정한 경우, 사용자가 링크를 클릭하기 전에 프리페칭(Prefetching)이 완료되지 않을 수 있습니다.

- 이것은 정적 경로와 동적 경로 모두에 영향을 미칠 수 있습니다.
- 이 경우, `loading.tsx` 파일이 아직 프리페칭되지 않았기 때문에 즉시 표시되지 않을 수 있습니다.
- 체감 성능을 개선하기 위해 `useLinkStatus` Hook을 사용하여 전환이 진행되는 동안 사용자에게 인라인 시각적 피드백을 표시할 수 있습니다. (예: 링크의 스피너 또는 텍스트 글리머)

```tsx
// app/ui/loading-indicator.tsx
'use client'

import { useLinkStatus } from 'next/link'

export default function LoadingIndicator() {
  const { pending } = useLinkStatus()
  return pending ? (
    <div role="status" aria-label="Loading" className="spinner" />
  ) : null
}
```

## 5. 프리페칭 비활성화 (Disabling Prefetching)

`<Link>` 컴포넌트에서 `prefetch={false}`로 설정하여 프리페치를 사용하지 않도록 선택할 수 있습니다. 이는 대량의 링크 목록(예: 무한 스크롤 테이블)을 렌더링할 때 불필요한 리소스 사용을 방지하는 데 유용합니다.

```tsx
<Link prefetch={false} href="/blog">
  Blog
</Link>
```

### 프리페칭 비활성화 시 단점

- **정적 라우팅**: 사용자가 링크를 클릭할 때만 가져옵니다.
- **동적 라우팅**: 클라이언트가 해당 경로로 이동하기 전에 서버에서 먼저 렌더링되어야 합니다.

> **권장 대안**: 프리페치를 완전히 비활성화하지 않고 리소스 사용량을 줄이려면, 마우스 호버 시에만 프리페치를 사용하면 됩니다. 이렇게 하면 뷰포트의 모든 링크가 아닌, 사용자가 방문할 가능성이 높은 경로로만 프리페치가 제한됩니다.

## 6. Hydration이 완료되지 않음 (Hydration Not Complete)

`<Link>`는 클라이언트 컴포넌트이기 때문에 라우팅 페이지를 프리페치하기 전에 하이드레이션(Hydration)해야 합니다. 초기 방문 시 대용량 자바스크립트 번들로 인해 하이드레이션이 지연되어 프리페칭이 바로 시작되지 않을 수 있습니다.

React는 선택적 Hydration (Selective Hydration)을 통해 이를 완화하며, 다음과 같은 방법으로 이를 더욱 개선할 수 있습니다.

- `@next/bundle-analyzer` 플러그인을 사용하면 대규모 종속성을 제거하여 번들 크기를 식별하고 줄일 수 있습니다.
- 가능하다면 클라이언트에서 서버로 로직을 이동합니다. (자세한 내용은 서버 및 클라이언트 컴포넌트 문서 참조)

## 7. 네이티브 히스토리 API (Native History API)

Next.js를 사용하면 기본 `window.history.pushState` 및 `window.history.replaceState` 메서드를 사용하여 페이지를 다시 로드하지 않고도 브라우저의 기록 스택을 업데이트할 수 있습니다. `pushState` 및 `replaceState` 호출은 Next.js 라우터에 통합되어 `usePathname` 및 `useSearchParams`와 동기화할 수 있습니다.

### window.history.pushState

- 브라우저의 기록 스택에 새 항목을 추가할 때 사용합니다.
- 사용자는 이전 상태로 돌아갈 수 있습니다.
- 예시: 제품 목록을 정렬할 때

### window.history.replaceState

- 브라우저의 기록 스택에서 현재 항목을 바꾸려면 이 기능을 사용합니다.
- 사용자는 이전 상태로 돌아갈 수 없습니다.
- 예시: 애플리케이션의 로케일(Locale)을 전환하는 경우

> **Locale(로케일)**: 사용자의 언어, 지역, 날짜/시간 형식, 숫자 표기법 등 사용자 인터페이스에서 사용되는 다양한 설정을 정의하는 문자열.

## 8. Server & Client Components 개요 (Introduction)

- 기본적으로 `layout`과 `page`는 **Server Component**입니다.
- 서버에서 데이터를 가져와 UI의 일부를 렌더링할 수 있고, 선택적으로 결과를 캐시(cache)한 후 클라이언트로 스트리밍(streaming)할 수 있습니다.
- 상호작용이나 브라우저 API가 필요한 경우 **Client Component**를 사용하여 기능을 계층화할 수 있습니다.
- Next.js에서 Server 및 Client Component가 작동하는 방식과 이를 사용하는 시기, 애플리케이션에서 이 컴포넌트들을 활용하는 방법에 대한 기본 개념을 파악하는 것이 중요합니다.


# 9월 30일 (수)

## 1. Static Site Generation (SSG)과 Streaming (스트리밍)

### 개념

- **Streaming(스트리밍)**: 서버에서 전체 UI나 데이터를 다 받아올 때까지 화면 출력을 블로킹하지 않고, 준비된 HTML 조각부터 클라이언트에 실시간으로 흘려보내(Stream) 전달하는 기술입니다.
- **SSG(정적 사이트 생성)와의 조화**: 빌드 타임에 미리 만들어둔 정적 HTML 껍데기(Skeleton)를 브라우저에 초고속으로 먼저 내려준 뒤, 느린 데이터 응답 부분만 스트리밍으로 채워 넣어 최상의 UX를 제공합니다.

### 핵심 동작 방식 (React Suspense)

1. 클라이언트가 페이지 요청 시, 미리 빌드된 `loading.tsx` 또는 `<Suspense>`의 `fallback` UI가 즉시 렌더링됩니다.
2. 서버는 백그라운드에서 데이터를 fetching하고, 완료되는 즉시 해당 UI 컴포넌트를 클라이언트로 보냅니다.
3. 클라이언트는 수신된 UI로 비동기 교체(Hydration)를 진행합니다.

### 코드 구조

```typescript
import { Suspense } from "react"

// 무거운 비동기 데이터 로딩 컴포넌트
async function HeavySlowComponent() {
  const response = await fetch("[https://api.example.com/slow-data](https://api.example.com/slow-data)", {
    cache: "force-cache",
  })
  const data = await response.json()

  return <div>완료된 데이터: {data.message}</div>
}

function LoadingSkeleton() {
  return <div className="animate-pulse">데이터를 불러오는 중입니다...</div>
}

export default function StreamingPage() {
  return (
    <main>
      <h1>스트리밍 적용 페이지</h1>
      {/* HeavySlowComponent가 로딩되는 동안 LoadingSkeleton이 먼저 보여집니다. */}
      <Suspense fallback="{<LoadingSkeleton"/>}>
        <HeavySlowComponent/>
      </Suspense>
    </main>
  )
}
```

3. Dynamic Params 및 Caching 제어 (dynamicParams)
   개념
   generateStaticParams로 지정하지 않은 새로운/알 수 없는 동적 경로로 사용자가 접근했을 때 처리할 동작을 제어합니다.

```
// generateStaticParams에 포함되지 않은 경로는 404 처리 (기본값: true)
export const dynamicParams = false
```

- true (기본값): generateStaticParams에 정의되지 않은 라우트로 접속 시, 요청 시점에 서버에서 렌더링(Dynamic Rendering) 후 캐시 목록에 추가합니다.

- false: generateStaticParams에 정의되지 않은 라우트로 접속 시 즉시 404 페이지(not-found)를 반환합니다. (알려진 경로만 strict하게 허용하고 싶을 때 사용)


## 9월 23일 (수)

## Slug (슬러그)의 이해

### 개념 및 원리

- Slug(슬러그)는 특정 페이지나 콘텐츠를 식별하기 위해 URL의 맨 마지막 부분에 붙는 사람이 읽을 수 있는 고유 문자열입니다.

- 기존 방식 (Query Parameter 또는 ID): /blog?id=102 또는 /blog/102

- Slug 방식: /blog/nextjs-routing-guide

### 왜 Slug를 사용하는가?

- SEO (검색엔진 최적화): 검색엔진은 URL 내부의 키워드를 분석합니다. URL에 nextjs-routing-guide 같은 키워드가 들어가면 검색 결과 상위 노출에 유리합니다.

- 사용자 경험 (UX): 사용자가 URL 링크만 보고도 어떤 내용의 페이지인지 미리 예측할 수 있습니다.

- 코드 깊이 보기

```TypeScript
import Link from "next/link"
import { posts } from "./posts"

export default function Page() {
  return (
    <div>
      <h1>블로그 목록</h1>
      <ul>
        {posts.map((post) => (
          // key 속성으로 post.slug 고유값을 전달하여 리액트 렌더링 최적화
          <li key={post.slug}>
            {/* 백틱(`)을 사용한 템플릿 리터럴로 동적 URL 생성 */}
            <Link href={`/blog/${post.slug}`}>{post.title}</Link>
          </li>
        ))}
      </ul>
    </div>
  )
}
```

## Dynamic Segments (동적 세그먼트)

### 개념 및 구조

- 데이터에 따라 URL 경로가 달라질 때, 폴더 이름을 대괄호 [param]로 감싸서 동적 파라미터를 수신하는 구조입니다.

- 디렉토리 구조 예시
  Plaintext
  app/
  └── blog/
  ├── page.tsx -> /blog (블로그 목록 페이지)
  └── [slug]/
  └── page.tsx -> /blog/hello-world, /blog/react-guide 등 (상세 페이지)

### 동작 원리

- 사용자가 /blog/nextjs-15로 접속합니다.

- Next.js는 [slug] 폴더를 감지하고, slug = "nextjs-15"라는 파라미터(params)를 page.tsx에 인자로 전달합니다.

- 해당 페이지 컴포넌트에서는 params.slug를 받아 DB나 API에서 해당하는 글을 조회합니다.

## Nesting Layout (중첩 레이아웃)

### 개념

- Next.js App Router는 상위 경로의 레이아웃 안에 하위 경로의 레이아웃이나 페이지가 감싸지는(Nesting) 구조를 가집니다.

## 레이아웃 중첩 구조 예시

Plaintext
app/
├── layout.tsx -> 루트 레이아웃 (<html>, <body>, 공통 Header/Footer)
└── blog/
├── layout.tsx -> 블로그 전용 레이아웃 (블로그 사이드바, 카테고리)
└── page.tsx -> 블로그 메인 콘텐츠
실제 렌더링 형태 (HTML 상)

```TypeScript
<RootLayout>
  <Header />
  <BlogLayout>
    <BlogSidebar />
    <BlogPage /> {/* {children} 자리에 하위 페이지가 삽입됨 */}
  </BlogLayout>
  <Footer />
</RootLayout>
```

중첩 레이아웃의 장점 (Partial Rendering)
상태 유지 (State Preservation): 페이지를 이동하더라도 부모 레이아웃(RootLayout, BlogLayout)은 리렌더링되지 않습니다. (예: Header의 검색창 입력값, 사이드바 스크롤 위치 유지)

네트워크 자원 절약: 변경되는 영역(children)의 HTML만 서버에서 받아와 교체하므로 화면 전환 속도가 빠릅니다.

4. searchParams와 동적 렌더링 (Dynamic Rendering)
   코드 세부 분석
   TypeScript
   export default async function ProductsPage({
   searchParams
   }: {
   // Next.js 15부터 searchParams는 비동기 객체(Promise)로 다루어야 합니다.
   searchParams: Promise<{ id?: string; name?: string }>
   }) {
   // await를 통해 Promise를 해제(unwrap)하고 기본값을 설정하는 구조분해 할당
   const { id = "non id", name = "non name" } = await searchParams

return (
<div>
<h1>Products Page</h1>
<p>id : {id}</p>
<p>name : {name}</p>
</div>
)
}

### searchParams 동작 방식

- URL: /products?id=10&name=keyboard

- 수신 객체: { id: "10", name: "keyboard" }

- 기본값 설정 (Default Value): 쿼리 파라미터가 비어있는 /products 접속 시, id는 "non id", name은 "non name"으로 fallback 처리됩니다.

- 왜 이 페이지는 '동적 렌더링(Dynamic Rendering)'이 되는가?
  Next.js의 렌더링 방식은 크게 정적 렌더링(Static)과 동적 렌더링(Dynamic)으로 나뉩니다.

1. 정적 렌더링 (Static Rendering)

- 시점: 프로젝트를 빌드할 때(npm run build).

- 원리: 서버에서 미리 HTML을 만들어 저장해 두고, 사용자가 들어오면 이미 만들어진 static HTML을 바로 내려줍니다. (속도가 매우 빠름)

2. 동적 렌더링 (Dynamic Rendering)

- 시점: 사용자가 요청할 때 (Request Time).

- 원리: 사용자가 접속할 때마다 서버가 실시간으로 데이터를 조회해서 HTML을 매번 새로 그립니다.

3. 자동 동적 전환 이유

- searchParams는 사용자가 접속 시점에 브라우저 주소창에 직접 입력하는 쿼리 스트링입니다.

- 빌드 시점 알 수 없음: npm run build를 수행하는 시점에는 어떤 사용자가 ?id=100으로 들어올지, ?id=999로 들어올지 미리 예측하는 것이 불가능합니다.

- Dynamic API 판정: Next.js는 searchParams, cookies(), headers() 같은 요소를 "요청 시점에만 알 수 있는 Dynamic API"로 분류합니다.

- 자동 전환: 따라서 searchParams를 읽어오는 컴포넌트가 포함된 페이지는 빌드 타임에 캐싱되지 않고, 사용자 요청 시마다 서버에서 새로 작동하는 동적 렌더링 페이지로 자동 전환됩니다.


## 9월 16일 (수)

# Next.js 학습 요약

## 1. 폴더 및 파일 컨벤션 (Folder & File Conventions)

Next.js(App Router 기준)는 파일 시스템 기반의 라우팅을 사용하며, 특수한 이름을 가진 파일들을 통해 레이아웃, 로딩, 에러 처리 등을 직관적으로 정의할 수 있습니다.

- **`page.js` / `page.tsx`**: 해당 경로(Route)의 고유한 UI를 담당하며, 퍼블릭(Public) 접근이 가능한 라우트를 생성합니다.
- **`layout.js` / `layout.tsx`**: 여러 페이지 간에 공유되는 공통 레이아웃(헤더, 푸터 등)을 정의합니다. 상태를 유지하며 페이지 전환 시 리렌더링되지 않습니다.
- **`template.js` / `template.tsx`**: `layout`과 유사하지만, 페이지가 이동할 때마다 **매번 새로운 인스턴스가 생성(마운트)**됩니다.
- **`loading.js` / `loading.tsx`**: React의 Suspense를 기반으로 작동하며, 해당 세그먼트의 데이터를 불러오는 동안 보여줄 로딩 UI(스켈레톤 등)를 정의합니다.
- **`error.js` / `error.tsx`**: 에러 발생 시 사용자에게 보여줄 Fallback UI를 정의합니다. 반드시 클라이언트 컴포넌트(`'use client'`)여야 합니다.
- **`not-found.js` / `not-found.tsx`**: 404 Not Found 상황에서 렌더링되는 컴포넌트입니다.

---

## 2. Next.js 동적 라우팅 (Dynamic Routes)

URL의 경로가 고정되지 않고 동적으로 변할 때 사용합니다.

- **기본 동적 라우트**: 폴더명을 대괄호로 감싸서 생성합니다.
  - 예: `app/blog/[id]/page.tsx` $\rightarrow$ `/blog/1`, `/blog/abc` 등으로 접속 가능
- **파라미터 전달 받기**: 컴포넌트의 `params` 프로퍼티를 통해 값을 비동기로(또는 동적으로) 꺼내어 사용할 수 있습니다.

  ```tsx
  // app/blog/[id]/page.tsx
  export default async function Page({
    params,
  }: {
    params: Promise<{ id: string }>;
  }) {
    const { id } = await params;
    return <div>My Post: {id}</div>;
  }
  ```

  # Next.js 프로젝트 구조화 (Organizing Your Project)

Next.js는 파일 시스템 기반의 라우팅 방식을 사용하므로, 프로젝트의 규모가 커질수록 체계적인 구조화 전략이 매우 중요합니다. Next.js 공식 문서에서 권장하는 대표적인 파일 및 폴더 구조화 방식은 다음과 같습니다.

## 1. 기능별 폴더 구조 (Feature-based / Colocation)

- **개념**: 관련된 컴포넌트, 스타일, 타입, 훅 등을 전역에 거대하게 두는 것이 아니라, **특정 기능이나 도메인(Feature) 단위로 응집**시켜 묶는 방식입니다.
- **특징**:
  - 코드를 찾기 쉽고 유지보수성이 향상됩니다.
  - 예: 전역에 `components/`, `hooks/`, `utils/`를 일일이 두기보다, 각 도메인 폴더 내부에 해당 기능 전용 파일을 응집시키는 형태입니다.

## 2. 프라이빗 폴더 (`_` 폴더)

- **개념**: 폴더명 앞에 언더스코어(`_`)를 붙여 생성하는 폴더입니다.
- **특징**:
  - Next.js 라우팅 시스템에서 **완전히 제외**됩니다. (예: `app/_components`는 URL 경로로 접근 불가)
  - 라우팅과 무관한 내부 컴포넌트, 유틸리티, 스타일 파일 등을 안전하게 숨기고 분리할 때 매우 유용합니다.

## 3. 라우트 그룹 (`(folder)`)

- **개념**: 폴더명을 소괄호(`(그룹명)`)로 감싸서 만드는 방식입니다.
- **특징**:
  - **URL 경로에 전혀 영향을 주지 않으면서** 폴더들을 논리적으로 그룹화할 수 있습니다.
  - 예: `app/(auth)/login/page.tsx`로 폴더를 구성하더라도, 실제 매핑되는 URL은 `/login`이 됩니다.
  - 레이아웃을 공유하지 않아야 하는 페이지들을 묶거나, 관리용 폴더로 구조를 깔끔하게 정돈할 때 사용합니다.

## 컴포넌트 구현 (components/SkeletonCard.tsx)

export default function SkeletonCard() {
return (

<div className="p-4 border rounded-md shadow animate-pulse space-y-4">
{/_ 이미지 영역 스켈레톤 _/}
<div className="w-full h-48 bg-gray-200 rounded-md"></div>

      {/* 텍스트 영역 스켈레톤 */}
      <div className="h-6 bg-gray-200 rounded w-3/4"></div>
      <div className="space-y-2">
        <div className="h-4 bg-gray-200 rounded"></div>
        <div className="h-4 bg-gray-200 rounded w-5/6"></div>
      </div>
    </div>

);
}

## loading.tsx에 적용

import SkeletonCard from "@/components/SkeletonCard";

export default function Loading() {
return (
<div className="grid grid-cols-3 gap-4 p-6">
<SkeletonCard/>
<SkeletonCard/>
<SkeletonCard/>
</div>
);
}

## 9월 9일 (수)

# Installation - 프로젝트 수동 생성

### [ package.json 파일에 스크립트 추가 ]

```json
// package.json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint",
    "lint:fix": "eslint --fix"
  }
}
```

- 등록한 스크립트는 애플리케이션 개발의 다양한 명령을 참조합니다.

- next dev: 개발 서버를 시작합니다.

- next build: 프로덕션을 위한 애플리케이션을 빌드합니다.

- next start: 프로덕션 서버를 시작합니다.

- next lint: ESLint를 실행합니다.

- 이제 Turbopack이 기본 번들러입니다. Webpack을 사용하려면 next dev --webpack 또는 next build --webpack을 실행하면 됩니다.

# Installation - 프로젝트 수동 생성

### [ app 디렉토리 생성 ]

- Next.js는 file-system Routing을 사용합니다. 즉, 애플리케이션의 Routing은 파일을 어떻게 구성되는가에 따라 결정됩니다.

- app 디렉토리를 생성하고, 그 안에 layout.tsx 파일을 생성합니다. 이 파일은 루트 레이아웃이 됩니다.

- 이 파일은 필수 파일이며 <html>과 <body> 태그를 포함해야 합니다.

```tsx
// app/layout.tsx
export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

# Installation - 프로젝트 수동 생성

- 초기 콘텐츠로 사용할 홈 페이지 "app/page.tsx"를 생성합니다.

```tsx
// app/page.tsx
export default function Page() {
  return <h1>Hello, Next.js!</h1>;
}
```

📁 app
├── layout.tsx ───┐
└── page.tsx ───┴──> /

# # 오류 처리

- 문서의 지시 대로만 처리하면 오류가 발생합니다.

- 타입스크립트 환경이 아니기 때문입니다.

- 타입스크립트(TypeScript) 환경에서 react와 react-dom을 사용할 수 있도록 타입 정의를 제공하는 패키지를 설치해야 합니다.

```bash
# Bash - pnpm
```

# Bash - npm

npm install -D @types/react @types/react-dom

| 구분          | 일반 설치 (`pnpm add <pkg>`)                    | 개발용 설치 (`pnpm add -D <pkg>`)                    |
| :------------ | :---------------------------------------------- | :--------------------------------------------------- |
| **등록 위치** | `package.json` 내 `dependencies`                | `package.json` 내 `devDependencies`                  |
| **용도**      | 실제 서비스 구동에 반드시 필요한 패키지         | 코드 빌드, 테스트, 린팅 등 개발할 때만 필요한 패키지 |
| **배포 환경** | 빌드 결과물에 포함되거나 프로덕션 서버에 설치됨 | `--production` 옵션 등으로 빌드/배포 시 제외됨       |
| **대표 예시** | React, Vue, Express, Axios, Lodash 등           | TypeScript, ESLint, Prettier, Vite, Jest 등          |

# # 이전 버전의 Next.js 프로젝트로 인식

# js나 jsx로 프로젝트를 진행하려고 해도 오류가 발생합니다.

# 이런 경우 추가로 react를 import 합니다.

### [ 수정 전 ]

```tsx
// app/layout.tsx
export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html>
      <body>{children}</body>
    </html>
  );
}
```

### [ 수정 후 ]

// app/layout.tsx
import React from 'react'

export default function RootLayout({
children,
}: {
children: React.ReactNode
}) {
return (

<html>
<body>{children}</body>
</html>
)
}

# Installation - 프로젝트 수동 생성

### [ 알아두면 좋은 정보 ]

- 루트 레이아웃을 만드는 것을 잊어버린 경우, Next.js는 개발 서버를 실행할 때(`next dev`) 자동으로 이 파일을 만듭니다.

- 프로젝트 루트에 있는 `src` 폴더를 사용하여 애플리케이션 코드와 구성 파일을 분리할 수 있습니다.

---

# Installation - 프로젝트 수동 생성

### [ public 디렉토리 생성 (선택 사항) ]

- 이미지, 글꼴 등의 정적 리소스를 저장하기 위한 public 디렉토리를 프로젝트 루트에 생성합니다.

- public 디렉토리를 생성하면 기본 URL(/)로 public 디렉토리 내부의 리소스를 참조할 수 있습니다.

- 예를 들어 `public/profile.png`는 `/profile.png`와 같이 참조할 수 있습니다.

```tsx
// app/page.tsx
import Image from "next/image";

export default function Page() {
  return (
    <Image alt="Profile" height="{100}" src="/profile.png" width="{100}" />
  );
}
```

# Installation - 프로젝트 수동 생성

### [ 개발 서버 실행 ]

1. 개발 서버를 시작하려면 다음 명령을 실행합니다: `pnpm dev`

2. 명령을 실행한 후 [http://localhost:3000](http://localhost:3000) 로 접속하면 App을 확인할 수 있습니다.

   > **# 수동으로 접속해야 합니다. (react와 다름)**

3. `app/page.tsx` 파일을 편집하고 저장하면, 브라우저를 통해 업데이트된 결과를 확인할 수 있습니다.

---

### [ TypeScript 설정 ] 최소 Typescript 버전 : v5.1.0

- Next.js는 TypeScript를 기본적으로 지원합니다.

- 프로젝트에 TypeScript를 추가하려면 파일 확장자를 `.ts` 또는 `.tsx`로 바꾸고 `next dev` 명령을 실행합니다.

  > **# 스크립트를 추가 했기 때문에 pnpm dev명령을 사용합니다.**

- 명령을 실행하면 Next.js가 필요한 종속성을 자동으로 설치하고, 권장 구성 옵션이 포함된 `tsconfig.json` 파일을 추가합니다.

---

# Installation - 프로젝트 수동 생성

### [ ESLint 설정 ]

- Next.js는 ESLint 또는 Biome을 사용한 린팅을 지원합니다.

- package.json의 scripts 파일을 통해 원하는 린터를 선택하고 직접 실행하세요.

```json
// package.json
{
  "scripts": {
    "lint": "eslint",
    "lint:fix": "eslint --fix"
  }
}
```

# Installation - 프로젝트 수동 생성

### [ ESLint 설정 ]

- Next.js는 ESLint 또는 Biome을 사용한 린팅을 지원합니다.

- package.json의 scripts 파일을 통해 원하는 린터를 선택하고 직접 실행하세요.

```json
// package.json
{
  "scripts": {
    "lint": "eslint",
    "lint:fix": "eslint --fix"
  }
}
```

# Installation - 프로젝트 수동 생성

- `baseUrl` 경로를 구성하는 것 외에도, "paths" 옵션을 사용하여 모듈 경로를 "별칭"로 사용할 수 있습니다.

- 예를 들어 다음 구성은 `@/components/*`를 `components/*`에 매핑합니다.

```json
// tsconfig.json or jsconfig.json
{
  "compilerOptions": {
    "baseUrl": "src/",
    "paths": {
      "@/styles/*": ["styles/*"],
      "@/components/*": ["components/*"]
    }
  }
}
```

# # baseUrl의 근본적인 문제

# baseUrl은 TypeScript 6.0부터 더 이상 사용되지 않음(Deprecated) 되었고, 7.0에서 완전히 삭제되었습니다.

# 과거에는 절대 경로와 모듈 별칭(Path Aliases)을 설정하기 위해 baseUrl이 필수적이었으나, 현재는 번들러와 TypeScript 컴파일러가 발전하면서 불필요한 레거시 설정이 되었습니다.

### [ 과거 설정 방식 (삭제 대상) ]

```json
{
  "compilerOptions": {
    "baseUrl": ".", //삭제 대상
    "paths": {
      "@/components/*": ["components/*"]
    }
  }
}
```

```json
{
  "compilerOptions": {
    // 1️⃣ baseUrl 삭제
    "paths": {
      // 2️⃣ 상대 경로의 기준점(./)을 명시적으로 적어 줌
      "@/*": ["./src/*"],
      // 다음과 같은 별칭이 의미가 있을까?
      "@/components/*": ["./src/components/*"]
    }
  }
}
```

# Installation

### [ Next.js 앱 업그레이드 ]

- Next.js 버전을 최신 상태로 유지하는 것이 좋습니다.

- 각 릴리스에는 새로운 기능과 함께 보안 패치, 버그 수정 및 성능 최적화가 포함되어 있으므로 최신 버전을 유지하면 개별 업그레이드의 크기를 줄일 수 있습니다.

- 다음 upgrade명령을 사용합니다.

```bash
# pnpm
pnpm next upgrade

# npm
# npx @next/codemod upgrade

# yarn
# yarn next upgrade

# bun
# bunx @next/codemod upgrade
```

- next업그레이드를 진행하면 패키지 내에 포함된 문서도 함께 업데이트됩니다.

- 업그레이드를 진행하면 node_modules/next/dist/docs/ 경로에 있는 next 패키지 내의 문서도 업데이트됩니다.

# # 자동 생성되는 항목

# 강의에서는 프로젝트를 자동으로 생성해서 사용합니다.

# 다음은 프로젝트를 자동 생성할 때 자동으로 생성되는 항목입니다.

- package.json 파일에 scripts 자동 추가 / public 디렉토리

- TypeScript 사용(선택) : tsconfig.json 파일 생성

- Eslint 설정 (선택) : .eslintrc.json 대신 eslint.config.mjs 파일 생성

- Tailwind CSS 사용 (선택)

- src 디렉토리 사용 (선택)

- App Router(선택), app/layout.tsx 파일 및 app/page.tsx

- Turbopack 사용(선택)

- import alias 사용 (선택) : **No**로 해도 tsconfig.json에 "paths" 자동 생성.

\* 수동으로 프로젝트를 생성할 때 추가적으로 해야 하는 작업을 자동으로 처리해 줍니다.

---

# # 용어 정의

- 이 장부터 이후에 사용될 몇가지 용어에 대한 설명입니다.

- 원문에는 route라는 단어가 자주 등장하고, 사전적 의미로는 "경로"입니다.

- route(라우트)는 "경로"를 의미하고, routing(라우팅)은 "경로를 찾아가는 과정"을 의미합니다.

- 그런데 path도 "경로"로 번역하기 때문에의 구별을 위해 대부분 routing(라우팅)으로 번역했습니다.

- directory와 folder는 특별한 구분 없이 나옵니다.

- 최상위 폴더의 경우 directory로 하위 폴더는 folder로 쓰는 경우가 많지만 꼭 그렇지는 않습니다.

- directory와 folder는 OS에 따라 구분되는 용어이기 때문에 같은 의미로 이해하면 됩니다.

- segment는 routing과 관련이 있는 directory의 별칭 정도로 이해하면 됩니다.

---

## 9월 2일 (수)

Git의 핵심 구조 및 동작 원리

Git은 프로젝트 상태를 추적하기 위해 세 가지 주요 영역을 사용합니다:

1. **작업 디렉토리 (Working Directory)**: 실제로 코드를 작성하고 수정하는 로컬 디렉토리.
2. **스테이징 영역 (Staging Area / Index)**: 다음 커밋(스냅샷)에 포함할 변경 사항들을 모아두는 준비 공간.
3. **로컬 저장소 (Local Repository, `.git`)**: 커밋을 통해 확정된 영구적인 변경 이력(스냅샷)이 기록되는 공간.

```

```
