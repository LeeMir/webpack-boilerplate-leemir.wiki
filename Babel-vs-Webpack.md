## Babel vs Webpack
### Babel
ES6+의 최신 문법들을 지원하지 않는 브라우저에서도 동작할 수 있게 해주는 Transpiler

### Webpack
모듈(JS)들을 하나의 파일로 번들링(Bundling)해주며, 모듈 개념이 없는 JS에서 모듈화(import | export)를 가능하게 함
번들링 과정에서 다양한 loader들을 통해 Transpile을 할 수도 있어 최적화(Tree shaking 등)가 가능함

### 이 둘이 없었다면..
모듈 파일들을 필요할 때마다 요청해서 각각 받아와야 함. 이 때, 의존 순서를 지키기 위해 올바른 순서로 script 태그들을 추가해야 함
모든 브라우저를 지원하기 위해 같은 기능을 하는 코드를 각 브라우저에 맞게 여러 번 작성해야 함(Polyfill을 직접 구현해야 함)