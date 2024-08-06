# Gogs配置jenkins自動觸發

[#](https://juejin.cn/post/7181051213708787768)

本文讲解的是jenkins使用Generic Webhook Trigger进行持续集成发版，注意, 不是Gogs webhook，但是可以和Gogs webhook进行搭配使用。

* 安装

我们需要在 **jenkins的插件** 管理里面搜索 **Generic Webhook Trigger** 进行安装