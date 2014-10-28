# 基本前端优化构建（Gulp版）

本文的基本前端优化指：

* 代码压缩、合并
* 静态资源版本管理

## 构建工具

[Grunt](http://gruntjs.com/)是广泛应用于大型前端项目的构建工具。但对于中小型项目而言，显得不够灵活。

我喜欢用[Gulp](http://gulpjs.com/)：

* Gulp很容易上手，认真阅读[官方文档](https://github.com/gulpjs/gulp/blob/master/docs/README.md)即可。
* Gulp通过管道流式构建，速度很快。
* Gulp代码优于配置的策略，使编写构建任务非常灵活。

推荐的插件：

* [gulp-browserify](https://www.npmjs.org/package/gulp-browserify) JS模块化构建 
* [gulp-uglifyjs](https://www.npmjs.org/package/gulp-uglifyjs) JS压缩 
* [gulp-minify-css](https://www.npmjs.org/package/gulp-minify-css) CSS压缩
* [gulp-concat](https://www.npmjs.org/package/gulp-concat) 合并
* [gulp-rev](https://www.npmjs.org/package/gulp-rev) 生成文件名带MD5的静态文件
* [gulp-rev-css-url](https://github.com/galkinrost/gulp-rev-css-url) 替换css文件里的url为带MD5的url

其中的JS模块化基于Browserify，下文详述。

### 前端模块化

前端模块化可以提高开发效率，这已经不是新鲜的话题。不熟悉的同学请了解：

* [CommonJS](http://wiki.commonjs.org/wiki/Modules/1.1)（[Node.js](http://nodejs.org/api/modules.html)、[Browserify](http://browserify.org/)）
* [requireJS](http://www.requirejs.org/)、[seaJS](http://seajs.org/docs/#docs)
* [ECMAScript6模块](http://www.infoq.com/cn/news/2013/08/es6-modules)

我选用的是[Browserify](http://browserify.org/)。理由如下：

* Browserify构建生成的代码是可以独立运行的，能够用`script`标签直接插入HTML代码中。相比requireJS/seaJS，少了加载器逻辑，代码量小很多。
* Browserify模块书写方式和Node.js完全一致，很大程度上，与我希望“统一”前后端语言的思想一致。对于个人开发者或者人手并不充裕的初创团队等，开发成本更低，也有活跃的Node.js社区作为支撑。
* 可以直接使用Node.js模块。事实上，不涉及文件IO等必须在服务器端执行的模块，都可以直接使用，无需额外封装。

Browserify的用法，请阅读[官方文档](https://github.com/substack/node-browserify#usage)。

需要注意的是，代码无法直接在浏览器使用，必须经过Browserify的构建。

有2种方法改善Browserify在开发过程中的构建效率：

1. 借助IDE自动构建，例如[WebStorm](http://www.jetbrains.com/webstorm/)的[File Watchers](http://blog.jetbrains.com/webide/2013/03/file-watchers-in-webstormphpstorm-6-a-k-a-background-tasks/)功能。
2. 开发时启用一个本地HTTP服务，通过形如`http://127.0.0.1:3000/module-id`的地址访问入口模块，实时构建并响应请求。可用的工具：[browserify-proxy](https://www.npmjs.org/package/browserify-proxy)。

HTML模板里输出`script`标签的位置，可以用一个函数替代，通过配置开关输出线上地址或者开发环境的地址。

### 配置分离

配置分离可以使部署上线的过程更简单。

把线上/开发环境的开关等分离到独立的配置文件。代码上线时，配置文件不直接覆盖，而是按需修改。

相关函数根据配置针对线上环境和开发环境返回不同的结果。这些代码上线时就可以直接覆盖了。