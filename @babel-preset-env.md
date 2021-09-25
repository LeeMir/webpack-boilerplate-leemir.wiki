```js
// babel.config.js

  ...

  presets: [
    [
      '@babel/preset-env',
      {
        modules: false,
        targets: {
          ie: 11,
          chrome: 58
        },
        useBuiltIns: 'usage',
        corejs: { version: 3, proposals: true },
      },
    ],
  ],

  ...
```

_****Babel은 혼자서는 아무런 동작도 하지 않는다.****_

`@babel/preset-env` 프리셋은 설정한 target에 맞는 문법 변환과 Pollyfill을 제공
- target : 설정하지 않으면 모든 ES6+를 변환함. 브라우저 점유율을 기준으로 설정할 수도 있고, 버전을 명시할 수도 있음.
- useBuiltIns : Pollyfill의 삽입 방식을 설정. 'usage'로 설정 시 실제 사용한 Pollyfill만 import할 수 있게 함.
- corejs : Pollyfill 그 자체. `useBuiltIns`와 함께 사용해야 함.
- modules : ES6+의 '`import` | `export`' 문법을 '`require` | `module.exports`'로 바꿔주는 옵션. false로 하면 동작하지 않으며, false로 해야 Webpack에서 Tree Shaking을 할 수 있음. [[관련 글]](https://medium.com/naver-fe-platform/webpack%EC%97%90%EC%84%9C-tree-shaking-%EC%A0%81%EC%9A%A9%ED%95%98%EA%B8%B0-1748e0e0c365)