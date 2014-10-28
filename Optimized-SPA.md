# SEO友好的WEB单页应用模型探索

## 概述

WEB单页应用（Single Page Application）能带来更好的用户体验。然而常见的单页应用实现方式，不够优雅。

我所构想的单页应用模型，期望实现：

1. 全站交互无页面刷新（单页应用基本特征）。
2. 前后端通信数据最小化，减少等待时间。
3. 0秒反馈，使用户尽可能觉察不到卡顿。
4. 保留浏览器原生前进、后退功能，使之符合用户预期。
5. SEO友好，且不需要针对爬虫进行额外处理。

最终都是为了提升用户体验。

本文针对这些目标探讨可行的实现模型。

## 对`a`标签点击动作的处理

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
    // history.pushState改变了URL后，后退或前进时触发
    addEventListener(window, "popstate", function(){
        // todo
    });
    // hashchange事件当页面HASH地址变化时触发
    addEventListener(window, "hashchange", function(){
        // todo
    });

对于IE6/7，并不支持hashchange事件，可以通过定时检查的方式模拟。[jquery-hashchange](https://github.com/cowboy/jquery-hashchange)是一种实现。这个插件对jQuery的依赖不深，可以fork成独立模块使用。

此外，对使用hashchange方案的浏览器，在页面载入时要检查`location.hash`的值，加载数据并渲染，恢复刷新前的浏览状态。

以上思路，实现了：

1. 对SEO友好

    `a`标签直接写完整的链接，对爬虫和用户都一样；实际运行时，监听`body`的`click`事件，劫持对`a`点击动作的冒泡，避免转跳。这比用“[#!](http://www.ruanyifeng.com/blog/2011/03/url_hash.html)”的方式，优雅得多。

2. 前进、后退正常使用

    得益于`popstate`、`hashchange`事件。当然实现细节还有相当多要考虑好的地方，目标是要符合用户预期，正确地恢复上一次/下一次浏览时的模样。

## 前后端通信模型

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

缓存还可以应用到数据URL。更新频率不高的数据，都可以直接缓存在变量里。需要考虑内存的使用量，缓存数据超过阀值时抛弃旧的缓存。

## 基本前端优化

做好前端优化的基本功，也能减少通信数据量：

* 代码压缩、合并
* 图片资源合并
* 静态资源版本管理

不赘述。此处提供一个[构建参考](https://github.com/yangjc/blog/wiki/Build-by-Gulp)。

## 0秒反馈

要实现良好的反馈效果，需要在交互设计上下功夫。当页面无转跳，用户点击了一个链接，即使只是等待500毫秒加载时间，还是会能感觉到卡顿。

这时候，需要一些自然的过渡动画来立即响应用户行为。小菊花、淡入淡出、平移等都可以尝试（这方面我还没有足够的经验，需要更多实践）。

实现动画时，务必优先使用CSS3。`transition`和`transform`配合使用可以实现很炫的效果，且性能优于操作DOM实现的动画。[贝塞尔曲线](http://zh.wikipedia.org/zh-cn/%E8%B2%9D%E8%8C%B2%E6%9B%B2%E7%B7%9A)也是必须了解的，这里有一个好用的工具：[cubic-bezier.com](http://cubic-bezier.com/)。

对不支持CSS3的浏览器，才考虑降级实现，例如用jQuery的`$.animate`。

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

## Riverside

我正在开发的个人项目，名为“Riverside”。命名出自我从小住在鉴江堤岸上、在江边长大，寄托对家乡的记忆。

Riverside前端基于本文描述的单页应用模型，后端基于[koa](http://koajs.com/)框架。希望可以早日完成与大家见面^_^。

## 参考资料

[单页应用SEO浅谈](http://isux.tencent.com/seo-for-single-page-applications.html)

[单页Web应用](http://www.zuojj.com/archives/472.html)

[前端工程与性能优化](http://fex.baidu.com/blog/2014/03/fis-optimize/)

[Manipulating the browser history](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/Manipulating_the_browser_history)

[caniuse.com](http://caniuse.com/)（统计浏览器对特性的支持情况）