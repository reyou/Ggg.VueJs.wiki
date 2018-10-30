***
* Vue.js 2.0
  * https://www.youtube.com/watch?v=z6hQqgvGI4Y
***
![](https://i.imgur.com/5xW9Q5L.png)
***
![](https://i.imgur.com/KNH7JC7.png)
***
### .eslintrc.js
* https://stackoverflow.com/questions/40453894/allow-semi-colons-in-javascript-eslint
```
// https://eslint.org/docs/user-guide/configuring

module.exports = {
  root: true,
  parserOptions: {
    parser: 'babel-eslint'
  },
  env: {
    browser: true,
  },
  extends: [
    // https://github.com/vuejs/eslint-plugin-vue#priority-a-essential-error-prevention
    // consider switching to `plugin:vue/strongly-recommended` or `plugin:vue/recommended` for stricter rules.
    'plugin:vue/essential',
    // https://github.com/standard/standard/blob/master/docs/RULES-en.md
    'standard'
  ],
  // required to lint *.vue files
  plugins: [
    'vue'
  ],
  // add your custom rules here
  rules: {
    // allow async-await
    'generator-star-spacing': 'off',
    // allow debugger during development
    'no-debugger': process.env.NODE_ENV === 'production' ? 'error' : 'off',
    "semi": 0,
    "quotes": 0,
    "space-before-function-paren": 0,
  }
}

```
***
