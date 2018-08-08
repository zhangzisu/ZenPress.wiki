本文档将指导您搭建一个ZenPress博客。

在阅读本文档前，请确保您的电脑已经安装最新版Git和nodejs+npm。

# 获取ZenPress API
ZenPress是基于静态页面的动态博客系统。你可以简单的理解为，ZenPress在静态页面托管服务，如Github Pages/Coding Pages上，搭建一个类似Wordpress的、支持在线博客管理、搜索、tag查询等等的动态博客。

为了实现这一点，仅仅使用静态页面是远远不够的。ZenPress博客系统应该与ZenPressServer配套使用，由后者负责数据的存储与处理。但是，由于省去了渲染与静态文件的开销，以及前端的缓存，使得一个建立在低配服务器（1核）上的ZenPressServer也可以同时支撑数十甚至上百ZenPress博客实例。

您可以[自行搭建服务器](https://github.com/ZhangZisu/ZenPressServer/wiki/%E5%AE%89%E8%A3%85%E9%85%8D%E7%BD%AEZenPressServer)，或者向已有的向外提供服务的ZenPressServer实列管理员联系。下面是一些服务提供者：

1. [ZhangZisu APIs](mailto:admin@zhangzisu.cn)，实例地址press.zhangzisu.cn

获取API后，您便可以进行下面的操作。
# 获取并配置ZenPress
执行`git clone https://github.com/ZhangZisu/ZenPress.git`来获得最新代码。

执行`cd ZenPress`进入项目目录。

执行`npm i`安装依赖。

执行`cp zenpress.config.example.js zenpress.config.js`并按照您的需要配置。

执行`cp service-worker.example.js service-worker.js`并按照您的需要配置。

执行`npm run serve`并在localhost:8080预览您的博客

执行`npm run build`并在`dist`目录下得到打包好的可发布静态内容，或者使用[ZenPressDepoly](https://github.com/ZhangZisu/ZenPressDepoly)进行自动化发布