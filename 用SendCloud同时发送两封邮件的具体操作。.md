实作员： 董明娟 记录员： 董明娟
### 1.邮件可以发送给用户的真实地址。

https://github.com/zoemorgan0516/websites/commit/ccc986e627564bea95e5eda8c26e36a838a87d4a

git commit -m "the site will send the email to user's email_address"

### 2.定制用户收到的邮件表头是不同站点的名字。

https://github.com/zoemorgan0516/websites/commit/e2f2da8774f7e0b3a2ed934246c1a2f3b30cd64f

git commit -m "DIY the Email [Site] to #{email.site.domain} "

### 3.可以发送两封邮件 & 用letter_opener这个gem是否发送成功。

https://github.com/zoemorgan0516/websites/commit/ce0a9483d494f2f6e75fe700bdbbc7da28558d67

备注：途中报不能用同一个端口打开两个邮件，解决方法就是添加2个端口。

### 4.解决用send_cloud 发邮件，一直报一个501 Command parsing failed的错误。
   https://github.com/zoemorgan0516/websites/commit/2449deffedaca4c0b3d2d970f9d33aee6e8caf8f
   git commit -m "use send cloud to send two email"
   https://github.com/zoemorgan0516/websites/commit/e44e73008687fab9869a5f3b266860fbfd9215fe
   git commit -m "501 Command parsing failed bug when using send_cloud sending email"