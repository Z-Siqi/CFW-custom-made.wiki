## 第一步：了解

首先你需要知道Clash for Windows是基于GO语言开发的代理程序。其UI内容主要是由 `程序根目录/resources/app.asar` 控制，而最关键的文件则是app.asar里的 `renderer.js`，大多数的更改将对这个文件进行。

