# 概述

单页应用（Single Page Application）能带来更好的用户体验。然而常见的单页应用实现方式，会有一些诟病之处。

而我所构想的单页应用模型，期望达到以下目标：

1. 全站交互 **无页面刷新** （单页应用基本特征）。
2. 前后端通信的 **数据最小化** ，减少等待时间。
3. **0秒反馈** ，使用户尽可能觉察不到停顿。
4. 保留浏览器原生 **前进、后退** 功能，使之符合用户预期。
5. **SEO友好** ，且不需要针对爬虫进行额外处理。

最终目标都是提升用户体验。

本文针对这些目标探讨可行的实现模型。

# 对`a`标签点击动作的处理

示例代码（仅描述基本原理，实现细节需要斟酌）：

    //绑定事件函数
    var addEventListener = window.addEventListener ?
       function(node, type, fn){ node.addEventListener(type, fn, false) } :
       function(node, type, fn){ node.attachEvent('on' + type, fn) };

    //事件代理
    function delegateEventListener(selector, listener){
        return function(e){
            var winEvt = window.event, target = winEvt ? winEvt.srcElement : e.target;
            selector(target) && listener.apply(target, arguments);
        };
    }

    // 对页面所有`a`标签添加事件代理
    addEventListener(
        document.getElementsByTagName("body")[0],
        "click",
        delegateEventListener(
            function(target){
                // 劫持当前页转跳的链接
                return target.tagName.toLowerCase() == 'a' && (!target.target || target.target == '_self');
            },
            function(e){
                // todo ajax方式加载数据并渲染内容

                // 修改当前URL，使后退按钮可用
                if (history.pushState) {
                    history.pushState("", this.href);
                    e.preventDefault(); // 禁止转跳
                } else {
                    // 不支持pushState，则通过修改当前页面HASH避免转跳
                    this.href = '#' + this.href;
                }
            }
        )
    );

    // 监听事件，以实现后退时重新渲染内容
    // history.pushState改变了URL，后退或前进时触发
    addEventListener(window, "popstate", function(){
        // todo
    });
    // hashchange事件当页面HASH地址变化时触发
    addEventListener(window, "hashchange", function(){
        // todo
    });

对于IE6/7，并不支持hashchange事件，可以通过定时检查的方式模拟。[jquery-hashchange](https://github.com/cowboy/jquery-hashchange)是一种实现。虽然它是jQuery插件，但对jQuery依赖不深，可以fork成独立模块使用。

此外，对使用hashchange方案的浏览器，在页面载入时要检查`location.hash`的值，加载数据并渲染，恢复刷新前的浏览状态。

以上思路，解决了以下问题：

1. SEO

    `a`标签直接写正常的链接，对爬虫和用户都一样；实际运行时，监听`body`的`click`事件，劫持点击动作，避免转跳。这样的实现，相比用“#!”的方式，优雅得多。

2. 前进、后退正常使用

    得益于`popstate`、`hashchange`事件。当然实现细节还有相当多要考虑好的地方，目标是要符合用户预期，正确地恢复上一次/下一次浏览时的模样。

# 前后端通信模型

实现前后端通信数据最小化，我的思路是：

1. HTML模板和数据分离。
2. 后端对直接访问的请求，返回完整渲染的HTML代码。
3. 后端对ajax方式的请求，返回JSON数据。
4. 前端ajax请求时，并发请求模板和数据。
5. 前端缓存模板，下次ajax不再重复传输。

前端ajax请求代码示例：

    function getTemplateURL(url){
        // todo 从URL分析获取请求模板的地址
        // 需要前后端进行约定，根据URL匹配的模式唯一确定一个模板名
    }

    function ajaxUrl(url){
        // todo 对url拼接一个标记，区别于直接访问的url
        // 例如url="/data/123"，则返回"/ajax/data/123"
        // 这样的好处是，很容易进行静态化处理
        // 如果不需要静态化，也可以通过一个配置开关直接返回原始url
    }

    function request(url, callback){
        var xmlhttp = win.XMLHttpRequest ? new XMLHttpRequest(): new ActiveXObject("Microsoft.XMLHTTP");

        xmlhttp.onreadystatechange = function(){
          if (xmlhttp.readyState == 4) {
            if (xmlhttp.status == 200) {
              callback(xmlhttp.responseText);
            } else {
              /* todo 异常处理 */
            }
          }
        };
        xmlhttp.onerror = function(){ /* todo 异常处理 */ };

        xmlhttp.open("GET", url, true);

        // 禁用缓存
        xmlhttp.setRequestHeader("If-Modified-Since", "0");
        // 标记请求来自ajax，不做静态化时，后端可以根据这个标记返回数据或者HTML
        xmlhttp.setRequestHeader('X-Requested-With', 'XMLHttpRequest');

        xmlhttp.send();
    }

    // 模板缓存
    var templateCache = {};

    function render(url, data){
        var template = templateCache[url];
        // todo 把数据渲染进模板
        // 根据url匹配的模式，把渲染后的html插入页面
    }

    // 请求数据并渲染
    function action(url){
        var data;

        var templateUrl = getTemplateURL(url);

        if (!templateCache[templateUrl]) {
            request(templateUrl, function(text){
                templateCache[templateUrl] = text;
                end();
            });
        }

        function end(){
            templateCache[templateUrl] && data && render(url, data);
        }

        request(ajaxUrl(url), function(text){
            data = typeof JSON == 'undefined' ? eval('(' + text + ')') : JSON.parse(text);
            end();
        });
    }

以上逻辑可能出现并发请求同一个模板的情况。建议使用[事件模块](https://www.npmjs.org/package/events)，用事件绑定代替回调来处理。

推荐使用[mustache](http://mustache.github.io/)这类前后端通用的模板引擎，模板文件前后端共用。

服务器端应开启Gzip压缩。另外，模板文件和JSON数据的字段名也可以通过重新编译的方式，把长变量名改短，进一步减小数据量。

缓存还可以应用到数据URL。更新频率不高的数据，都可以直接缓存在变量里。

# 0秒反馈

要实现良好的反馈效果，需要在交互设计上下功夫。当页面无转跳，用户点击了一个链接，即使只是等待500毫秒加载时间，还是会能感觉到卡顿。这时候，需要一些自然的过渡动画来淡化卡顿感。亦即，要对用户的每一个动作立刻反馈，一瞬间都不能令用户出现“我都点了为什么还TM没反应？！”的想法，才算是好的体验。

加小菊花、淡入淡出、平移等都可以尝试（这方面我还没有足够的经验，需要更多实践）。

实现动画时，务必优先使用CSS3。`transition`和`transform`配合使用可以实现很炫的效果，且性能优于操作DOM实现的动画。[贝塞尔曲线](http://zh.wikipedia.org/zh-cn/%E8%B2%9D%E8%8C%B2%E6%9B%B2%E7%B7%9A)也是必须了解的，这里有一个好用的工具：[cubic-bezier.com](http://cubic-bezier.com/)。

对不支持CSS3的浏览器，才考虑降级用操作DOM的方式实现动画，例如jQuery的`$.animate`。

检测是否支持`transition`的示例代码（改写自[swipe](https://github.com/thebird/Swipe)）：

    exports.noTransition = function(a) {
        var undefined,
            props = ['transitionProperty', 'WebkitTransition', 'MozTransition', 'OTransition', 'msTransition'];

        for ( var i in props ) {
            if (a.style[ props[i] ] !== undefined) {
                return 0;
            }
        }

        return 1;
    }(document.createElement('a'));

CSS3的动画性能更优，这一点在移动端浏览器上表现尤为明显，谨记。

# 基本前端优化

做好前端优化的基本功，对前端加载时间的优化有正面影响。主要包括：

* 代码压缩、合并
* 图片资源合并
* 版本管理（避免缓存的不利影响）

不赘述。此处提供一个达到以上目标的构建实例。

## 构建工具和脚本

[Grunt](http://gruntjs.com/)是广泛应用于大型前端项目的构建工具。但对于中小型项目而言，显得不够灵活。

我喜欢用[Gulp](http://gulpjs.com/)。

* Gulp很容易上手，认真阅读[官方文档](https://github.com/gulpjs/gulp/blob/master/docs/README.md)即可。
* Gulp通过管道流式构建，速度很快。
* Gulp代码优于配置的策略，使编写构建任务非常灵活。

示例：

    

# 题外：开发效率

## 前端模块化

前端模块化可以提高开发效率，这已经不是新鲜的话题。不熟悉的同学请了解：

* [CommonJS](http://wiki.commonjs.org/wiki/Modules/1.1)（[Node.js](http://nodejs.org/api/modules.html)、[Browserify](http://browserify.org/)）
* [requireJS](http://www.requirejs.org/)、[seaJS](http://seajs.org/docs/#docs)
* [ECMAScript6模块](http://www.infoq.com/cn/news/2013/08/es6-modules)

我选用的是[Browserify](http://browserify.org/)。理由如下：

* Browserify合并生成的代码是可以独立运行的，能够用`script`标签直接插入HTML代码中。相比requireJS/seaJS，少了加载器逻辑，代码量小很多。
* Browserify模块书写方式和Node.js完全一致，很大程度上，与我希望“统一”前后端语言的思想一致。对于个人开发者或者人手并不充裕的初创团队等，开发成本更低，也有活跃的Node.js社区作为支撑。
* 可以直接使用Node.js模块。事实上，不涉及文件IO等必须在服务器端执行的模块，都可以直接使用，无需额外封装。

Browserify的用法，请阅读[官方文档](https://github.com/substack/node-browserify#usage)。

需要注意的是，代码无法直接在浏览器使用，必须经过Browserify的构建。

有2种方法改善Browserify在开发过程中的构建效率：

1. 借助IDE自动构建，例如[WebStorm](http://www.jetbrains.com/webstorm/)的File watchers功能（参考《[File Watchers in WebStorm/PhpStorm 6](http://blog.jetbrains.com/webide/2013/03/file-watchers-in-webstormphpstorm-6-a-k-a-background-tasks/)》）。
2. 开发时启用一个本地HTTP服务，通过形如`http://127.0.0.1:3000/module-id`的地址访问入口模块，实时构建并响应请求。可用的工具：[browserify-proxy](https://www.npmjs.org/package/browserify-proxy)。

HTML模板里输出`script`标签的位置，可以用一个函数替代，通过配置开关输出线上地址或者开发环境的地址。

## 配置分离

把线上/开发环境的开关等分离到独立的配置文件。代码上线时，配置文件不直接覆盖，而是按需修改。

相关函数根据配置针对线上环境和开发环境返回不同的结果。这些代码上线时就可以直接覆盖了。

# 参考资料

[单页应用SEO浅谈](http://isux.tencent.com/seo-for-single-page-applications.html)

[单页Web应用](http://www.zuojj.com/archives/472.html)

[前端工程与性能优化](http://fex.baidu.com/blog/2014/03/fis-optimize/)

[Manipulating the browser history](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/Manipulating_the_browser_history)

[caniuse.com](http://caniuse.com/)（统计浏览器对特性的支持情况）

# Riverside

基于以上思路，我正在开发的个人项目，名为“Riverside”。命名出自我从小长大的房子，建在鉴江堤岸上——寄托一种思乡的感情。

Riverside后端基于[koa](http://koajs.com/)框架，数据库采用[Redis](http://www.redis.io/)+[Mysql](http://www.mysql.com/)。希望可以早日完成与大家见面^_^。