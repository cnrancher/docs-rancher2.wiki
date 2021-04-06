## 概述

本文描述了[Issue #492](https://github.com/cnrancher/docs-rancher2/issues/492) 的问题、排查过程及解决方法。文档网页使用的框架由 Docusaurus 提供，搜索框由 Algolia DocSearch 提供。Docusaurus 和 Algolia DocSearch 是开源的，可以免费为其他开源软件或服务提供支持。

本文的目的是记录一下排查和解决这个问题的思路和实操过程，如果恰好有同行使用的也是 Algolia DocSearch 且碰到类似的问题，可以参考以下思路。

## 问题现象

通过 Rancher 文档页面的搜索框输入关键字进行搜索时，单击返回的链接，有一些链接会跳转到 404 页面。

## 问题排查

在这里有一个值得思考的问题：到底是什么导致了一些链接出现404，而另一些链接是正常的？这些链接的共同点和区别是什么？

## 时间线

### 2020 年 8 月

2020 年 8 月开始，陆续有用户反映，通过 Rancher 文档页面的搜索框输入关键字进行搜索时，单击返回的链接，会跳转到 404 页面。由于 DocSearch 客服团队在欧洲，两地有时差，以及 DocSearch 客服工作量很大，所以沟通所需的时间成本比较高。经过 1~2 周的时间与 Algolia DocSearch 客服团队沟通，基本确定了触发这个问题的原因：

导致这个现象的原因是因为能够访问 rancher 中文文档的有以下两个链接：

1. 旧链接： https://rancher2.docs.rancher.cn/
2. 新链接： https://docs.rancher.cn/

不论用户使用的是哪个链接访问 Rancher 中文文档官网，能看到的内容都是一样的。

启用新链接之后，没有更新 Algolia DocSearch 中`rancher.json`的链接，所以触发了这个问题。Algolia DocSearch 客服帮忙把配置文件中的链接重新添加了一遍之后（添加的依然是老链接 https://rancher2.docs.rancher.cn/）
，搜索框的功能就恢复正常，至此事情告一段落。当时也没有去深究背后的原因，觉得能用就行了。

### 2020 年 11 月

2020 年 11 月和 12 月的时候，Rancher 中国团队完成了 Rancher2.5.x、K3s、Octopus、Harvester 等的中文文档更新。在这个时候，8 月份已经解决了的问题又出现了：通过 Rancher 文档页面的搜索框输入关键字进行搜索时，单击返回的链接，会跳转到 404 页面。

这个时候我们首先想到的是 Algolia DocSearch 的时效性，它会每隔 24 小时爬取一次网站上面的所有链接，以获取在过去的 24 小时内网站的修改。换句话说，需要 24~48 小时之后，搜索框才会更新新增和删除的文档链接。具体的表现为：新增的文档链接需要 24-48 小时之后才会出现在搜索框的返回结果内，而删除的文档链接需要 24-48 小时之后才会从搜索框的返回结果消失。

我们等了好几天，随着 Algolia DocSearch 爬取了多次最新链接之后，问题依然存在。显然问题不在 Algolia DocSearch 这一方，一定是 Rancher 文档网页里面的某一个或者多个地方关于 Algolia 的对接和配置，或者是`rancher.json`有问题。

## 解决方法

于是我们又找到了万能的 DocSearch 客服团队，看看他们是否能够帮忙解决问题。很不幸这次的问题没那么简单，应该是由于新旧链接替换之后，新链接在 DocSearch 那边没有对应的 sitemap.xml 而导致扫不出来结果。

了解了导致问题出现的原因之后，我们就从两方面入手解决开始解决这个问题了：

1. 首先是把 8 月份客服帮忙解决问题的邮件回复翻了出来，找到他修改的代码和提交的 PR，照葫芦画瓢改一个再交上去。
2. 然后是跟现在对接的客服沟通，如何生成新的 sitemap.xml，所幸 DocSearch 提供了插件和详细的操作说明，操作起来也不太难。

在第一步的时候出现了一个小插曲：8 月份客服帮忙解决问题的邮件回复里面带着他提交的 PR 链接，而顺着链接找过去对应的代码库，找不到 rancher 对应的`rancher.json`文件。找过去之后我一度怀疑是不是找错了地方，直到发现最上方有一行小字：我们客户太多了，只能够显示前 1000 位客户的配置文件，按字母 a~z 排序，例如`a.json`...一直到`z.json`，后面还有 2000 多位客户的配置文件无法在页面显示。

先 git clone 到本地看看再说，一看果然有`rancher.json`，上面配置的链接还是旧的，于是就把链接替换为新的，然后交了个 PR，等审核和合入。

然后在第二步的时候按照 DocSearch 提供的说明，首先在命令行界面 cd 到文档所在的文件夹，运行以下命令添加 sitemap 插件：

```
yarn add @docusaurus/plugin-sitemap
```

然后在`docusaurus.config.js`里面添加了以下代码：

```js
plugins: [
        [
            "@docusaurus/plugin-sitemap",
            {
                cacheTime: 600 * 1000, // 600 sec - cache purge period
                changefreq: "weekly",
                priority: 0.5,
                trailingSlash: false,
            ,
        ],
```

在第一步提交的 PR 合入 DocSearch 的 master 分支后，将第二步的修改合入到 Rancher 中文文档的 master 分支，上线生产环境之后，搜索框的问题就解决了。

## 复盘和回溯

根据时间线来看，导致问题的 PR 应该出现在 **2020 年 8~12 月，涉及`docusaurus.config.js`的修改**。8 月份有 1 个修改`docusaurus.config.js`的 PR，修改的原因是百度统计插件失效了，我们看`plugins`的时候发现没有百度统计插件，反而有一坨这个玩意：

```js
plugins: [
        [
            "@docusaurus/plugin-sitemap",
            {
                cacheTime: 600 * 1000, // 600 sec - cache purge period
                changefreq: "weekly",
                priority: 0.5,
                trailingSlash: false,
            ,
        ],
```

我们误以为它是没用的，就把这段代码删除了，替换为百度统计插件：

```js
plugins: ["@docusaurus/plugin-baidu-analytics"],
```
**此刻我们修复了百度统计插件失效的问题，同时在无意中引入了搜索框失效的问题。**

**根据问题现象来看，搜索框能够正常返回所有 8 月之前添加的文档页面，而 8 月份之后删除的页面不会消失，8 月份之后新增的页面不会显示。恰好也印证了上述的猜测。**

也就是说，这段时间实际发生的事情是这样的：
1. 2020 年 8 月：误删除搜索框相关代码，导致8月之后更新的文档和搜索框返回的结果对应不上。Algolia客服在他们的代码库中修改了Rancher的网页链接，然后在rancher搜索框里面试了一下，实测返回结果有效，则认为所有返回结果都有效，然后告诉我 it works now，那么我也认为algolia官方的人是对的。实际上误删除相关代码之后只能通过重新插入代码才会让搜索框完全生效。
1. 2020 年 11 月：发现问题根因并重新插入代码，最后问题得以解决。

## 参考资料

1. [如何添加 Docusaurus sitemap 插件](https://v2.docusaurus.io/docs/api/plugins/@docusaurus/plugin-sitemap)
1. [Algolia docsearch-configs](https://github.com/algolia/docsearch-configs)
