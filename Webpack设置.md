Webpack设置
---
### 基本设置
```javascript
const path = require('path');
module.exports = {
    entry: './entry.js', // 入口文件
    output: {
        path: path.join(__dirname, '/dist'),  // 输出地址
        filename: 'bundle.js' //文件名
    },
    module: {
        loaders: [
            { test: /\.js|jsx$/, loaders: ['babel'] } // 模块加载器Loader
        ]
    }
}
```

#### 常用Loader
- style-loader 样式loader
- css-loader css loader
- babel-loader es loader
