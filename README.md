## 1.进入Maileroo

如图，点击`Connect Domain`，选择`Maileroo Domain`，点击`Continue`

![1.png](./images/1.png)
![2.png](./images/2.png)

## 2.添加域名并获取`Sending Keys`

在输入框中输入你想要的前缀，如`zhischooler`，后面不需要再加`maileroo.app`

然后点击`Claim Domain`，等待几秒创建完成，再点击，来到Sending Keys板块，点`+ New Key`，填写`Name`，这里填用途，当然也可以随便填，再点击`Create Key`

复制一下
![3.png](./images/3.png)
![4.png](./images/4.png)
![5.png](./images/5.png)
![6.png](./images/6.png)
![7.png](./images/7.png)

## 3.发信测试

来到代码编辑器，粘贴代码，记得替换`<>`里的内容：
**注意！要先安装Maileroo SDK：`pip install maileroo`**
```python
import os
from maileroo import MailerooClient, EmailAddress
client = MailerooClient("<你的sending-key>")
ref = client.send_basic_email({
    "from": EmailAddress("<你的邮箱前缀>@<你申请的域名前缀>.maileroo.app", "<发信名称>"),
    "to": [EmailAddress("<收信人邮箱>", "<称呼>")],
    "subject": "<邮件主题>",
    "html": "<HTML内容>",
    "plain": "<纯文字正文>",
})

print("Reference ID:", ref)
```

看到 Reference ID 后，去后台该域名的 Sending → Logs 查状态，delivered 才算送达；同时翻一下收件箱的垃圾邮件文件夹。QQ 邮箱如果没收到，日志里的 reason 就是原因。

最后检查一下。至此成功

![8.png](./images/8.png)
