> [!TIP]
> ### **开通和配置支付宝支付**

> [!NOTE]
> 1.登录支付宝开放平台openhome.alipay.com
> 点击创建网页/移动应用

> ![](static/images/images/screenshot_1716192226055.png)

> [!NOTE]
> 2.填写应用名称、绑定商家账号、上传图标、应用类型选择网页应用，点击创建

![](static/images/images/screenshot_1716192576720.png)
 > [!NOTE]
> 3.创建好应用进入配置，点击开发设置，设置接口加签方式

![](static/images/images/screenshot_1716192953408.png)

 > [!NOTE]
> 4.加签方式选择证书

 > [!NOTE]
> 5.下载并打开“密钥工具”

![](static/images/images/screenshot_1716193202688.png)

 > [!NOTE]
> 6.打开支付宝开放平台密钥工具，加签方式选择证书，加密算法选择RSA2，填写支付宝主账号或公司名称，点击生成CSR文件，生成后可以看到生成的CSR文件和密钥。
![](static/images/images/screenshot_1716365035319.png)

 > [!NOTE]
> 7.上传CSR文件，短信验证后
确认上传
![](static/images/images/screenshot_1716275754542.png)

> [!NOTE]
> 8.下载证书，把证书全部下载到本地，下载完成后复制到刚刚的密钥工具文件夹

![](static/images/images/screenshot_1716275959337.png)

> [!NOTE]
> 9.登录管理后台，点击系统设置-全局设置-支付宝设置，把支付宝APPID复制过来，填好相对应的支付宝公钥、商户应用私钥、支付宝根证书

![](static/images/images/screenshot_1716277355316.png)
![](static/images/images/screenshot_1716366369529.png)
![](static/images/images/screenshot_1716276380790.png)

> [!NOTE]
> 10.支付宝回调地址改为后台域名地址，点击提交
![](static/images/images/screenshot_1716362933961.png)

> [!NOTE]
> 10.回到支付宝开放平台，点击产品绑定，选择支付，电脑网站支付、手机网站支付、选择资金，添加字转账到支付宝账户（特别说明：没有开通电脑网站支付，手机网站支付的产品需要根据网页提示信息去开通）

> [!NOTE]
> 11.回到应用详情，提交审核。

















