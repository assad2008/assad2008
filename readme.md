![上官江 · @assad2008，心广](assets/jiang.svg)

你好，我是**上官江**。我写后端，也写固件，喜欢给自己做些每天用得上的东西。

2012 年，我用 PHP 写了 [apns.php](https://github.com/assad2008/apns/blob/85c340a3eef59213fef3bcd835755efd3e03dfa7/apns.php)，给 iPhone 发推送。文件头的署名是 **Yee**。

十几年过去，这个署名有了自己的邮箱，会发短信，还学会了开口说话。

## 一个逗号，值 540 毫秒

[**YeeXiaozhi**](https://github.com/assad2008/yee_ai_chat) 是我做的桌面语音助手。我给 ESP32-C3 写了固件，也用 Python 写了接收和处理语音的服务。

板子每 20 毫秒发来一帧声音。最难判断的，偏偏是没声音的时候。**我是在想下半句，还是在等回答？**

在[断句测试](https://github.com/assad2008/yee_ai_chat/blob/c13014707ea42e9f01f23820c527772fe52b62b0/agent_server/tests/test_vad_adaptive.py#L91-L104)里，我给同一句「你好」换了个标点。

> **「你好。」** 等 220 毫秒，可以接话。<br>
> **「你好，」** 等 760 毫秒，先别抢话。

2013 年写 [Python 中文分词扩展](https://github.com/assad2008/Python-scws) 时，我琢磨怎么把一句话切开。如今，我琢磨怎么让机器别把人的话打断。

## 少翻几个邮箱，多接一块板

我想让指定邮箱里的验证码直接出现在手机短信里。为此，我把云端的邮箱和桌上的 4G 网关接了起来。

- **[Yee Mail](https://github.com/assad2008/yeemail) 收信。** 我基于 [cloud-mail](https://github.com/maillab/cloud-mail) 做了这套多域名邮箱，跑在 Cloudflare Workers 上。有的邮件把验证码 `012345` 拆进[六个表格单元格](https://github.com/assad2008/yeemail/blob/055a4ba06f1b311eff89d13a9e4b1dc2fdd4604f/mail-worker/test/otp-sms.spec.js#L11-L17)，得把它拼回来，开头的 `0` 也不能丢。
- **[YeeESP32C4G](https://github.com/assad2008/yee-esp32c-4g) 发短信。** ESP32-C3 管队列，ML307A 负责收发。断电重启后，队列里的任务还在。请求超时了，用同一个业务编号重试，网关也能认出是同一条短信。

早年写 [flwatch](https://github.com/assad2008/flwatch) 时，我就把邮件和短信配成了一对。那时用 Python 多进程检查网站和主机，一有异常就发邮件、发短信。后来，连邮箱和短信网关也成了自己的项目。

## 我的工作台

| 项目 | 有意思的地方 |
| --- | --- |
| [YeeBKChipAI](https://github.com/assad2008/bk7258-ai) | 叫声「小艾小艾」就能唤醒的双屏 AI 玩具。闲下来时，左眼看天气，右眼看时间。 |
| [AirSMS](https://github.com/assad2008/air780e-smsgateway) | 短信网关的另一种做法。让 Air780E 模组直接跑 Lua，自己领任务、回报发送结果。 |
| [YeeESP3C](https://github.com/assad2008/yee_esp32_3c) | 一台 1.9 英寸的触屏时钟。扫码配网，抬眼看天气，翻页查农历。 |

## 写给自己用的工具

- **写博客。** 早年用 Tornado 写了 [YeePress](https://github.com/assad2008/yeepress)。到了 [Flask Blog](https://github.com/assad2008/flask_blog)，在网页上点「发布」，存下来的也是 Markdown 文件，方便用 Git 追踪每一次改稿。
- **开新项目。** 我把常用的 PHP 项目结构整理成了 [Yaf Skeleton](https://github.com/assad2008/Yaf-Skeleton) 和 [YeeSlim3](https://github.com/assad2008/YeeSlim3)。两边都用得上的日期统计、中文处理和订单号生成，收进了 [PHP 函数库](https://github.com/assad2008/php-functions)。
- **少查几次数据库。** 一页有 50 条评论，显示作者名要查 50 次吗？我在 [EqBaseModel](https://github.com/assad2008/eq_base_model) 里给 Eloquent 加了个方法，把作者 ID 去重，一次查齐，再按 ID 整理成对照表。
- **给代码上色。** [npp-golang](https://github.com/assad2008/npp-golang) 小到只用一个 XML 文件。导入 Notepad++，`go`、`chan`、`defer` 就有了颜色。

---

小时候习字，爱读古文。没想到多年后写起代码，还在琢磨句读和留白。

**虽穷而志坚，虽微而心广。**

[全部仓库](https://github.com/assad2008?tab=repositories) · [X / Twitter](https://twitter.com/assad2008) · [LinkedIn](https://www.linkedin.com/in/assad2008/)
