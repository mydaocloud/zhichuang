
# 消息队列配置
```
配置之前请先删除以下php的禁用函数
proc_open
pcntl_signal
pcntl_signal_dispatch
pcntl_fork
pcntl_wait
pcntl_alarm
```
![](static/images/.topwrite/assets/image_1759053378367.png)
### 使用Supervisor配置消息队列

#### 设置PHP命令版本
##### 1、修改宝塔命令行的PHP版本，将命令行的PHP版本和站点的PHP版本保持一致
![](static/images/.topwrite/assets/image_1758858030653.png)
![](static/images/.topwrite/assets/image_1758858051349.png)

#### 安装Supervisor
##### 2. 宝塔软件商店搜索Supervisor并安装
![](static/images/.topwrite/assets/image_1758858149172.png)

#### 添加守护进程

##### 3.安装完成之后，点击设置-添加守护进程
![](static/images/.topwrite/assets/image_1758858215962.png)

##### 4.启动用户选择WWW，运行目录选择程序的根目录(和application目录同级目录)，输入下方命令，保存即可。
![](static/images/.topwrite/assets/image_1758858360338.png)
![](static/images/.topwrite/assets/image_1758858282581.png)
```
php think queue:listen --queue
```
![](static/images/.topwrite/assets/image_1759025578134.png)

##### 5.添加完成显示如下图

![](static/images/.topwrite/assets/image_1758858554860.png)

#### 注意：如果添加完成无法显示，请删除Supervisor并重启宝塔面板重新安装

