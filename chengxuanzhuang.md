> [!TIP]
> ### **安装配置**

> [!NOTE]
> 1、登录宝塔，找到软件商店，点击运行环境，分别安装Nginx 、MySQL5.6+、PHP7.2，安装完成点击设置重启配置

![](static/images/images/screenshot_1715668000920.png)
> [!NOTE]
> 2、找到PHP7.2，点击设置

![](static/images/images/screenshot_1715668823220.png)

> [!NOTE]
> 3、设置PHP7.2
点击安装扩展，安装fileinfo、redis、swoole-loader
![](static/images/images/screenshot_1715668617379.png)

> [!NOTE]
> 4、 安装**swoole-loader**
* 在系统安装包`/application/install/swoole_loader72.so` php 版本的 swoole_loader文件，复制。
![](static/images/.topwrite/assets/swoole_loader.png)
* 粘贴到 php 的扩展目录：例如7.2的为：/www/server/php/72/lib/php/extensions/no-debug-non-zts-20170718
![](static/images/.topwrite/assets/image_1762914786559.png)
* 在文件尾部增加代码 extension = swoole_loader72.so 然后保存。
* 注意：需要名称和当前 PHP 的扩展安装目录中的文件名一致


> [!NOTE]
> 5、重载PHP7.2，选择左侧服务，点击重启或者重载配置完成PHP7.2的配置

![](static/images/images/screenshot_1715669258890.png)

> [!TIP]
> ### **新建站点**

> [!NOTE]
> 1、 登录宝塔后台，点击宝塔面板左侧菜单，选择网站，点击添加站点

 ![](static/images/images/screenshot_1715670378141.png)

 > [!NOTE]
> 2、填写解析好的后台域名，数据库选择mysql，php版本选择7.2，填写完成点击提交

> ![](static/images/images/screenshot_1715670956295.png)

> [!NOTE]
> 3、上传安装包，找到刚刚新建的站点，点击根目录进入文件管理，上传文件

![](static/images/images/screenshot_1663744648806.png)
![](static/images/images/screenshot_1663744865605.png)

上传成功后解压

![](static/images/images/screenshot_1663745040349.png)

解压完成后，打开文件，选择所有文件，剪切到根目录

![](static/images/images/screenshot_1663745340201.png)


3、网站目录 选择 运行目录 设置为/public

![](static/images/images/screenshot_1663745535018.png)

4、伪静态 选择 thinkphp

![](static/images/images/screenshot_1663745642654.png)

5、SSL证书：如下图选择 Let's Encrypt， 选择刚建好的站点，点击申请，申请成功后选择强制https,点击保存。

![](static/images/images/screenshot_1663745738807.png)


## 程序安装
1、申请成功后，把域名复制到浏览器中打开，点击安装后，选择同意进入下一步

![](static/images/images/screenshot_1658476686072.png)

2、点击下一步

![](static/images/images/screenshot_1658476947742.png)

3、进入参数配置前，需先在服务器上建立数据库，将数据库名称、数据库用户名和数据库密码填入对应位置。
**特别注意：数据库名称和数据库用户名不能带有 ‘.’ 符号或者其他特殊符号**。

![](static/images/images/screenshot_1663746032395.png)

点击下一步，完成安装，然后进入后台，输入密码，登录系统

