> [!TIP]
> **一、授权登录出现 openid获取失败原因**

1、小程序配置自己的 appid和AppSecret

2、域名必须配置SSL证书

> [!TIP]
> **二、海报生成不了的原因**

**1、getimagesize ssl证书验证失败 因站点ssl证书问题 **
解决方法参考：[https://blog.csdn.net/nbaqq2010/article/details/120655211](https://blog.csdn.net/nbaqq2010/article/details/120655211)

下载 CA 证书  
你可以从[http://curl.haxx.se/ca/cacert.pem](http://curl.haxx.se/ca/cacert.pem)下载 或者 使用微信官方提供的证书中的 CA 证书 rootca.pem 也是同样的效果。

在 php.ini 中配置 CA 证书  
只需要将上面下载好的 CA 证书放置到您的服务器上某个位置，然后修改 php.ini 的 
curl.cainfo = /usr/local/openssl/cacert.pem
openssl.cafile=/usr/local/openssl/cacert.pem
重启 php-fpm 服务即可。
** 2、小程序未发布**
> [!TIP]
> **三、文章资源文档无法在线打开预览和转发下载的原因**

>1、把文档地址中的**域名**加入微信小程序的**服务器域名**后重新进入小程序
例如此文档地址：https://zpcms.oss-cn-beijing.aliyuncs.com/public/uploads/20221213/ccdecd4b862d552e8123dfce443d58bd.doc
域名为：zpcms.oss-cn-beijing.aliyuncs.com

> [!TIP]
> **四、如何批量同步**

系统设置-全局设置-业务设置-设置主资源库地址，资源管理-主资源库-批量同步
> [!TIP]
> **五、用户购买会员后某些权益还是无法实现**

需要查看 会员特权设置  此权益是否包含在特权免费里面，以及查看所属的VIP套餐 的折扣设置项有没有设置 。 如果有， 需要取消掉。
> [!TIP]
> **六、系统后台忘记密码怎么办**

数据库里修改    替换 zp\_admin 字段值  
password：b137d02f5a9e8df8750c7edb1308dca5  
salt：564581  
默认是 ： 123456ab
> [!TIP]
> **七、如何修改图标及版权所有**
> ![](static/images/images/screenshot_1716453874931.png)

系统后台修改版权所有：\\application\\manage\\view\\index\\main.html
图标修改：网站目录\\public\\static\\admin\\images\\logo.png  制作一个同名LOGO同名文件 上传替换
系统登录页面技术支持修改：\\application\\manage\\view\\index\\index.html

  


                                                                                          


