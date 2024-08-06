# Gogs WebHook 與 Jenkins搭配

[#](https://ithelp.ithome.com.tw/articles/10211018)

* Gogs WebHook 功能說明

```
Gogs WebHook的功能是，只要一觸發功能，就可以把你Git資料傳到你的Jenkins裡面，
他只幫你觸發執行Jenkins建置，記得要設定你的原始碼管理，才能真正的把Gogs原始碼pull下來。
```

* gogs webhook

```
gogs webhook：Gogs是一款轻量级的自助Git服务，webhook是一种机制，用于在代码仓库中发生特定事件时触发外部服务的通知。
通过配置gogs webhook，可以在代码仓库中的某些事件（例如代码推送、分支创建等）发生时，向Jenkins发送HTTP请求，
从而触发Jenkins的构建任务。
```


## 1 . 幫Jenkins安裝 Gogs Webhook 套件

## 2 . 在Jenkins 建立專案


輸入專案名稱->選擇建置 Free-Style 軟體專案->OK



* 設定原始碼管理

輸入你Git的位置->Add->Jenkins

![](https://github.com/daniel-qa/Integration-test/blob/main/PIC/%E8%A8%AD%E5%AE%9A%E5%8E%9F%E5%A7%8B%E5%8E%9F%E7%AE%A1%E7%90%86-git.png?raw=true)

ex:

```
http://192.168.1.2:10000/daniel/GogsDemo.git
```


輸入Gogs帳號->Gogs密碼->Add

![](https://github.com/daniel-qa/Integration-test/blob/main/PIC/%E8%BC%B8%E5%85%A5Gogs%E5%B8%B3%E5%AF%86.png?raw=true)

檢查是否有成功

看到有Gogs Webhook代表你套件有安裝成功然後按儲存

![](https://github.com/daniel-qa/Integration-test/blob/main/PIC/Gogs%20Webhook.png?raw=true)

看到這個畫面代表建置成功

![](https://github.com/daniel-qa/Integration-test/blob/main/PIC/%E5%BB%BA%E7%BD%AE%E6%88%90%E5%8A%9F%E7%95%AB%E9%9D%A2.png?raw=true)

## 3.在Gogs設定Webhook

在Gogs裡面選擇你要與Jenkins掛勾的倉庫，這裡我以Test倉庫為例

按倉庫設置

![](https://github.com/daniel-qa/Integration-test/blob/main/PIC/gogs%20%E5%80%89%E5%BA%AB%E8%A8%AD%E7%BD%AE.png?raw=true)

管理Web鉤子->添加Web鉤子->Gogs

![](https://github.com/daniel-qa/Integration-test/blob/main/PIC/gogs%E6%B7%BB%E5%8A%A0webhook.png?raw=true)


設定Webhook內容

在裡面你可以選擇你想要觸發事件的方法

| 項次 | 欄位名稱   | 設定格式                                                             |
|------|------------|----------------------------------------------------------------------|
| 1    | 推送地址   | `http(s)://<你的Jenkins地址>/gogs-webhook/?job=<你的Jenkins專案名>`   |
| 2    | 密鑰文本   | 你Jenkins專案設定的密碼                                               |
| 3    | 添加Web鉤子 |                                                                      |

![](https://github.com/daniel-qa/Integration-test/blob/main/PIC/gogs%E6%B7%BB%E5%8A%A0webhook%E7%9A%84%E8%A8%AD%E5%AE%9A.png?raw=true)

EX

```
http://192.168.0.244:8080/gogs-webhook/?job=MyGogs
```

這樣代表設定成功並我來進入**編輯**測試一下

![](https://github.com/daniel-qa/Integration-test/blob/main/PIC/%E6%B8%AC%E8%A9%A6webhook.png?raw=true)

按測試推送

![](https://github.com/daniel-qa/Integration-test/blob/main/PIC/%E6%8C%89%E6%B8%AC%E8%A9%A6%E6%8E%A8%E9%80%81.png?raw=true)

## 4.檢查Jenkins 是否真的有傳送到資料

看到有 #1點進去有Gogs-ID的紀錄代表成功和Gogs做連結了

![](https://github.com/daniel-qa/Integration-test/blob/main/PIC/jenkins%E6%9C%89%E6%94%B6%E5%88%B0webhook.png?raw=true)

![](https://github.com/daniel-qa/Integration-test/blob/main/PIC/jenkins%E6%9C%89%E6%94%B6%E5%88%B0webhook-%E5%BB%BA%E7%BD%AE%E6%88%90%E5%8A%9F.png?raw=true)