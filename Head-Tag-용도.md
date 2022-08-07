- 용도
  - 모든 페이지마다 헤드 요소를 삽입할 수 있다.
  - 모든 페이지마다 head 태그 안에 style, script, meta, title 태그 등 을 사용할 수 있다.
- 사용 예시
```javascript
import Head from 'next/head'

export default function Home() {
  return (
    <div>
      <Head>
        <title>This page has a title 🤔</title>
        <meta charSet="utf-8" />
        <meta name="viewport" content="initial-scale=1.0, width=device-width" />
      </Head>

      <h1>This page has a title 🤔</h1>
    </div>
  )
}

```

- 참고 링크
  - https://nextjs.org/docs/api-reference/next/head
  - https://github.com/vercel/next.js/tree/canary/examples/head-elements