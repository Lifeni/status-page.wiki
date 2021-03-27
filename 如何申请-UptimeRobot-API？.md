### 目录

- [登录或注册 UptimeRobot 账号](#登录或注册-uptimerobot-账号)
- [添加 Monitor 来监控站点](#添加-monitor-来监控站点)
- [获得一个只读的 API Key](#获得一个只读的-api-key)

### 登录或注册 UptimeRobot 账号

进入 [UptimeRobot 官网](https://uptimerobot.com/)，右上角登录或者注册。

如果你已经登陆了账号，请看下一节。

### 添加 Monitor 来监控站点

进入 [Dashboard 页面](https://uptimerobot.com/dashboard#mainDashboard)，点击左上角 `Add New Monitor`，添加一个 Monitor。

![Add New Monitor](https://file.lifeni.life/github/wiki/status-page/1.webp)

在 `Monitor Type` 中选择要监控的方式：

如果只是简单的监控一个网站，可以选择 `HTTP(s)`；

如果要监控一个页面里是否 包含/不包含 某个关键词，就选 `Keyword`；

另外两个 `Ping` 和 `Port` 都很好理解，这里不再详细描述，可以自己试试。

![Monitor Type](https://file.lifeni.life/github/wiki/status-page/2.webp)

选择监控类型之后需要填写这次监控的名称、监控的网站和监控的时间间隔，最后选择右边要进行通知的邮箱，点右下角创建按钮就可以了。

![Monitor Settings](https://file.lifeni.life/github/wiki/status-page/3.webp)

### 获得一个只读的 API Key

进入 [设置页面](https://uptimerobot.com/dashboard#mySettings)，在页面最后，有一个 `API Settings`，其中有三种 Key。

`Main API Key` 用来控制所有的 Monitor，包括写入权限，所以为了安全 **不要用这个**；

`Monitor-Specific API Keys` 是针对某一个 Monitor 的 Key，只能获取某一个 Monitor 的信息，同时也是只读的；

`Read-Only API Key` 是可以获取所有添加的 Monitor 的 Key，也是只读的，所以 **推荐使用这个**。

![API Settings](https://file.lifeni.life/github/wiki/status-page/4.webp)

如果没有创建就点击 `Create ...` 进行创建，然后把获得的 Key 复制到配置文件或者环境变量里就可以了。

![API Key](https://file.lifeni.life/github/wiki/status-page/5.webp)
