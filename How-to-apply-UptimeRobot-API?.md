### Table of contents

- [Login or register UptimeRobot account](#login-or-register-uptimerobot-account)
- [Add some monitors](#add-some-monitors)
- [Get a Read-Only API key](#get-a-read-only-api-key)

### Login or register UptimeRobot account

Go to [UptimeRobot official website](https://uptimerobot.com/) and login or register in the upper right corner.

If you are already logged into your account, please see the next section.

### Add some monitors

Go to [Dashboard page](https://uptimerobot.com/dashboard#mainDashboard), click `Add New Monitor` in the top left corner to add a Monitor.

![Add New Monitor](https://file.lifeni.life/github/wiki/status-page/1.webp)

In the `Monitor Type`, select the type of monitoring you want to do.

If you are simply monitoring a website, you can choose `HTTP(s)`.

If you want to monitor whether a page contains/does not contain a keyword, select `Keyword`.

The other two `Ping` and `Port` are well understood, so you can try them yourself without further details.

![Monitor Type](https://file.lifeni.life/github/wiki/status-page/2.webp)

After selecting the monitoring type, you need to fill in the name of the monitoring, the monitored website and the monitoring interval, and finally select the mailbox to be notified on the right, and click the Create button at the bottom right corner.

You can create it by clicking the right button.

![Monitor Settings](https://file.lifeni.life/github/wiki/status-page/3.webp)

### Get a Read-Only API key

Go to [Settings page](https://uptimerobot.com/dashboard#mySettings), at the end of the page, there is an `API Settings`, where there are three kinds of Key.

`Main API Key` is used to control all Monitor, including write access, so for security **don't use this**.

`Monitor-Specific API Keys` is a Key for a particular Monitor, which can only get information about a particular Monitor, and is also read-only.

`Read-Only API Key` is the Key that can get all the added Monitors, which is also read-only, so **this is recommended**.

![API Settings](https://file.lifeni.life/github/wiki/status-page/4.webp)

If it is not created, click `Create ...` to create it, and then copy the obtained key to the configuration file or environment variable.

![API Key](https://file.lifeni.life/github/wiki/status-page/5.webp)
