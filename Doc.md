# 简介
本项目用于抓取校园卡消费记录，可以顺便导出到钱迹。配合 Tasker 等应用可以实现每日自动抓取导出

# 需求
- 输入
	- 自动从校内校园卡网站抓取卡流水
- 输出
	- 导出为 csv
	- 输出结果至命令行
	- 导入记账软件（例如钱迹）
- 其他
	- 可配置性


# 设计
## 输入
首先抓取来源是校园卡网站 202.114.64.162，只能从校内访问，提供了两种登录方式
1. 帐号密码登录（需要验证码）
2. 跳转统一身份认证（cas.whu.edu.cn）登录（校内不需要验证码）

连接校内网的情况下统一身份认证只需要帐号密码，除非同环境多次输错帐号密码，否则不会跳验证码。考虑到反正校园卡网站也只能内网访问，于是决定使用这种方式登录。

因为没有提供 api，最初使用 [Selenium](https://www.selenium.dev/)。但考虑钱迹的话，发现钱迹的自动化接口只能在 Android 上使用，而 [Termux](https://termux.dev)（Android 上的终端模拟器，用来运行本项目） 内并不能方便地实现 Selenium 需要的 WebDriver。

于是之后尝试分析了下登录过程，好在登录部分没有刻意混淆，花时间阅读 js 后成功复现。最终使用 requests 库实现。

登录之后内容抓取较为普通，具体分析即可。

## 处理
返回数据本身已是 json 格式。
至于数据记录与分析应该交给更专业软件没必要硬造轮子。

## 输出
钱迹需要的 uri 格式参考[官方文档](https://docs.qianjiapp.com/plugin/auto_tasker.html) 拼接即可，在 Android 设备上使用 Termux 调用 uri，配合 Tasker 实现自动执行。可惜钱迹只对 Android 开放了自动化接口，且这种方式程序似乎无法获取调用情况，即使失败也只有 Toast 提示。~~建议换记账方式。~~
命令行输出方便观察与调试，csv 格式处理与导入较为方便，于是也都提供了

## 配置
- 配置文件：每日定时执行使用配置文件较为方便
- 环境变量：用户名密码可以通过环境变量指定，虽然并非最佳实践
- 命令行参数：多次执行时不便修改配置


# 实现
主体部分 `main.py`， `src/whulogin.py` 处理登录相关，`src/cardflow.py` 抓取数据并处理，`src/config.py` 处理配置相关，`src/qianji` 将数据导出钱迹。
其中钱迹部分较为简单，且选项多因人而异，故主要作为数据使用示例，没有配置支持。

主要文件结构
```
.
├── .gitignore
├── README.md
├── config.ini
├── main.py
├── requirements.txt
└── src
    ├── cardflow.py
    ├── config.py
    ├── qianji.py
    └── whulogin.py
```

# 使用
参考 [README.md](https://github.com/SkyBird233/whucardflow/blob/master/README.md)

# 扩展
1. 登录部分可以复用，特别是统一身份认证，完成登录后可以抓取更多内容
2. 配合 Termux、Tasker 和钱迹实现每日自动记账
