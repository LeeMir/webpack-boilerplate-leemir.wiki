```javascript
// webpack.dev.js
const { merge } = require('webpack-merge');
const common = require('./webpack.common.js');

module.exports = merge(common, {
  mode: 'development',
  devtool: 'inline-source-map',
  devServer: {
    static: './dist',
  },
});
```

```javascript
// webpack.prod.js
const { merge } = require('webpack-merge');
const common = require('./webpack.common.js');

module.exports = merge(common, {
  mode: 'production',
  devtool: 'source-map'
});
```

```javascript
// package.json
  ...

  "scripts": {
    "start": "webpack serve --open --config webpack.dev.js",
    "build": "webpack --config webpack.prod.js"
  },

  ...
```

webpack.config.js로 개발을 진행할 경우, 언제나 같은 옵션으로 번들링이 된다.

그런데 tree shaking과 같은 최적화는 `webpack v5` 기준, mode를 `'production'`으로 설정해야 자동으로 이루어진다.

또, 이런 최적화는 개발할 때에는 필요가 없기도 하고, 난독화 같은 경우에는 디버깅하는 입장에서 한숨만 나온다.

#### 따라서, 상황에 따라 webpack.config.js를 따로 작성했으면 좋겠다!

매우 간단하게도 package.json에서 스크립트를 따로 작성한 후 webpack.config.js를 분리하면 된다.

이 때, 서로 공통되는 부분이 있기 마련이므로 그 부분은 `webpack.common.js`로 빼낸 후 `webpack-merge`를 이용해 합치면 된다.