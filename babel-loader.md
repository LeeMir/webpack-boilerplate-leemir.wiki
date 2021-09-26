```javascript
// webpack.config.js
  ...

      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: {
          loader: 'babel-loader'
        }
      },

  ...
```
webpack을 이용해 번들링을 할 때 babel도 같이 실행해 트랜스파일링을 할 수 있게 해준다.