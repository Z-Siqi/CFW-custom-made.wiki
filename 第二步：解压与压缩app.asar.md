# 使用asar工具进行解压

**app.asar 当然不能直接用 Nodepad++ 之类的工具直接打开 (否则几乎是乱码)，所以在更改之前需要先解压它**

当然普通的压缩工具是解压不了的，因此需要使用专门的工具安装

## Linux 解压工具安装方法

* 首先打开命令控制台并安装npm组件
* 输入`apt-get install npm`以进行安装
* npm安装好之后就可以安装asar工具了
* 因此输入`npm install -g asar`进行安装
* 完成后即可开始使用

## Windows 解压工具安装方法

* 首先下载并安装 [Node.js](https://nodejs.org/en) 应用
* 安装完成后打开命令控制台 (cmd)
* 输入`npm install -g asar`以进行安装asar工具
* 完成后即可开始使用

# 解压和压缩方法
使用命令进行解压

* 解压命令模板：`asar extract [压缩文件路径] [解压文件夹创建路径]`

* 压缩命令模板：`asar pack [文件夹路径] [压缩文件名创建路径]`

## 例子

### 解压
首先假设D盘中只有app.asar文件，那么将表示:
````
D:\app.asar
````

那么开始解压它:
* 输入 `asar extract D:\app.asar D:\files`
* 执行完成后将会得到一个名为 files 的文件夹

D盘将会是这样的：
````
D:\app.asar
D:\files
````

而解压后的文件则在files的目录下。

### 压缩
D盘现在是这样的
````
D:\app.asar
D:\files
````
在压缩前先删除掉 `app.asar` 文件(为了防止搞混)，那么D盘将会是这样：
````
D:\files
````
那么开始压缩它：
* 输入 `asar pack D:\files D:\app.asar`
* 执行完成后将会重新得到一个名为 app.asar 的文件

D盘将会变成这样：
````
D:\app.asar
D:\files
````
而新的 app.asar 就是你刚才压缩好的文件

# FAQ
**安装使用apt-get安装时出错怎么办？**
* 尝试先更新apt-get然后再试
* 命令 `apt-get update && apt-get upgrade`




# 编辑的文件

需要编辑的文件在app.asar中。

具体位置是`app.asar/dist/electron/renderer.js`

打开文件后你会发现文件里只有几行，几乎没法阅读或更改。因此需要用一些工具让它变得方便阅读

## 格式化

可以随便搜一些线上[js格式化](https://www.strerr.com/js-format.html)的工具然后格式化js文件以方便更改。

格式化后就可以得到方便阅读的代码片，然后就可以开始编辑了 (编辑用的文件是已经汉化后的)

# 去除更新

首先找到新版本出现时的提示相关代码片(Ctrl + F调出搜索) :
![Picture1](https://user-images.githubusercontent.com/77391690/235599455-b20536e8-3b4a-4d1c-9566-7bfd14d54bd1.png)

查看后，可以发现 `var e = this` 是检测到新版本时将出现的内容源头

![Picture2](https://user-images.githubusercontent.com/77391690/235599695-f516fccf-f7d9-4994-bdb4-53a2d60aca27.png)

要让那个面板消失的最简单的办法就是把this替换为null  (null的中文意思是 空 )

![Picture3](https://user-images.githubusercontent.com/77391690/235599799-346cea0a-7d3e-4109-b973-7dd5fc7718f3.png)

然后封包后到Clash for Windows后你会发现点击版本时(主页标题右边的版本号)将不会有任何反应，但是版本号右边更新位置的 `New` 图标还在，这时候就需要去移除这个图标了
(同样用搜索找到相关代码片)

![Picture4](https://user-images.githubusercontent.com/77391690/235600205-c3d00623-ef44-496e-83bb-13b3cc193d12.png)

查看后可以判断出`new-version-tag`是红色图标背景，而`[e._v("New")]`则是文本内容

![Picture5](https://user-images.githubusercontent.com/77391690/235600492-ee9a7a28-4933-4361-81c8-b3fcec1de8af.png)

最简单的办法就是把它们移除

![Picture6](https://user-images.githubusercontent.com/77391690/235600697-d01b4e7c-58ba-43ea-8508-551538d1035b.png)

再次应用到clash后你将发现更新已经完全移除，但是设置中还有个碍眼的选项，因此需要继续移除

![Picture7](https://user-images.githubusercontent.com/77391690/235600933-67d319ab-70f6-4873-8392-1319c1b5f1d4.png)

移除方法也很简单，首先可以从图片中看到两段代码：
* `staticClass:"item"`
* `"SwitchView"`
* `[e._v("有新版本时提醒")]`

然后将它们的`item`，`SwitchView`和`有新版本时提醒`给移除掉就好了
* `staticClass:""`
* `""`
* `[e._v("")]`

封包后广告移除就完成了

# 去除广告
还是先通过搜索找到相关代码片：

![Picture8](https://user-images.githubusercontent.com/77391690/235602377-f9fffcd8-87b8-4619-9054-a0f540d46f5f.png)

定位到详细代码块后可以发现这些关键字段
* `[e._v("广告")]`
* `"ad-img-list"`
* `"ad-img"`
* `"lazy-image-view"`

![Picture9](https://user-images.githubusercontent.com/77391690/235603568-6c29905d-faec-4be3-995e-726b8b5ba02f.png)

然后用同样的方法将其移除
* `[e._v(")]`
* `""`
* `""`
* `""`

![Picture10](https://user-images.githubusercontent.com/77391690/235604209-c1e5b75b-e70e-461c-ac0f-4b79e6ac0f91.png)

移除并封包后广告移除就完成了

