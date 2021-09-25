
```js

// babel.config.js  

  ...

  plugins: [
    ["@babel/plugin-proposal-class-properties", { "loose": true }]
  ],

```

class에서 public field를 사용할 수 있게 한다.

loose: true를 주면 코드 길이를 더 줄일 수 있다. [[관련 글]](https://simsimjae.tistory.com/447)