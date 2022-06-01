# PHP_Robot项目文档

* * *

> 开发PHP_Robot不可或缺的就是词库，PHP_Robot项目文档将为您讲述如何去编写它~

![](http://blog.loyin.top/upload/attach/202205/1_1652338767596.webp)

&nbsp;

## 框架提供的静态变量

* * *

    public static $HOST;//服务端监听地址
    public static $PORT;//服务端监听端口
    public static $MASTER ;//主人QQ号码
    public static $DEBUG;//是否开启调试模式
    public static $AUTH_GROUP;//授权的QQ群号码
    public static $SAFE_MODE;//是否开启安全模式

<table style="border-collapse: collapse; width: 99.9865%; height: 327px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 32.3874%; height: 21px;">调用方式</td>
<td style="width: 32.3874%; height: 21px;">可能的值</td>
<td style="width: 32.3874%; height: 21px;">作用</td>
</tr>
<tr style="height: 51px;">
<td style="width: 32.3874%; height: 51px;">
<pre>Robot::$HOST</pre>
</td>
<td style="width: 32.3874%; height: 51px;">127.0.0.1</td>
<td style="width: 32.3874%; height: 51px;">配置分发器IP</td>
</tr>
<tr style="height: 51px;">
<td style="width: 32.3874%; height: 51px;">
<pre>Robot::$PORT</pre>
</td>
<td style="width: 32.3874%; height: 51px;">10000</td>
<td style="width: 32.3874%; height: 51px;">配置分发器端口</td>
</tr>
<tr style="height: 51px;">
<td style="width: 32.3874%; height: 51px;">
<pre>Robot::$MASTER</pre>
</td>
<td style="width: 32.3874%; height: 51px;">3451709080</td>
<td style="width: 32.3874%; height: 51px;">主人的QQ</td>
</tr>
<tr style="height: 51px;">
<td style="width: 32.3874%; height: 51px;">
<pre>Robot::$DEBUG</pre>
</td>
<td style="width: 32.3874%; height: 51px;">true or false</td>
<td style="width: 32.3874%; height: 51px;">debug模式开关</td>
</tr>
<tr style="height: 51px;">
<td style="width: 32.3874%; height: 51px;">
<pre>Robot::$HOSTAUTH_GROUP</pre>
</td>
<td style="width: 32.3874%; height: 51px;">array(783742193)</td>
<td style="width: 32.3874%; height: 51px;">&nbsp;开启机器人的群组</td>
</tr>
<tr style="height: 51px;">
<td style="width: 32.3874%; height: 51px;">
<pre>Robot::$SAFEMODE</pre>
</td>
<td style="width: 32.3874%; height: 51px;">true or false</td>
<td style="width: 32.3874%; height: 51px;">暂时不开启</td>
</tr>
</tbody>
</table>

&nbsp;

## 框架提供的成员方法

* * *

### getCompleteMessage()

* * *

作用：获取完整消息

无需传入参数，返回完整消息。

&nbsp;

### setCompleteMessage()

* * *

作用：设置完整消息

<table style="border-collapse: collapse; width: 99.9865%; height: 42px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 32.3874%; height: 21px;">传入参数</td>
<td style="width: 32.3874%; height: 21px;">参数示例</td>
<td style="width: 32.3874%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 21px;">
<td style="width: 32.3874%; height: 21px;">
<pre>$complete_message</pre>
</td>
<td style="width: 32.3874%; height: 21px;">

getCompleteMessage()

</td>
<td style="width: 32.3874%; height: 21px;">完整消息内容</td>
</tr>
</tbody>
</table>

&nbsp;

### setMessageType()

* * *

作用：设置消息类型

<table style="border-collapse: collapse; width: 99.9865%; height: 42px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">
<pre>$message_type</pre>
</td>
<td style="width: 33.3112%; height: 21px;">

setMessageType()

</td>
<td style="width: 33.3112%; height: 21px;">消息类型</td>
</tr>
</tbody>
</table>

![](upload/attach/202205/1_1652337578889.webp)

&nbsp;

### getMessage()

* * *

作用：获取消息内容

无需传入参数，返回消息内容。

&nbsp;

### getUserId()

* * *

作用：获取发送消息者的QQ

无需传入参数，返回发送消息者的QQ。

&nbsp;

### getSelfId()

* * *

作用：获取自己的QQ号

无需传入参数，返回自己的QQ号。

&nbsp;

### getNickname()

* * *

作用：获取发送消息者的昵称

无需传入参数，返回发送消息者的昵称。

&nbsp;

### getGroupId()

* * *

作用：获取发送消息者的昵称

无需传入参数，返回发送消息者的昵称。

&nbsp;

### getCard()

* * *

作用：获取卡片消息

无需传入参数，返回卡片消息。

&nbsp;

### getMessageId()

* * *

作用：获取消息ID

无需传入参数，返回消息ID。

&nbsp;

### setMessage()

* * *

作用：设置消息为

<table style="border-collapse: collapse; width: 99.9865%; height: 42px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">
<pre>$message</pre>
</td>
<td style="width: 33.3112%; height: 21px;">

Hello

</td>
<td style="width: 33.3112%; height: 21px;">消息内容</td>
</tr>
</tbody>
</table>

&nbsp;

### setUserId()

* * *

作用：设置用户ID

<table style="border-collapse: collapse; width: 99.9865%; height: 42px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">
<pre>$user_id</pre>
</td>
<td style="width: 33.3112%; height: 21px;">

3451709080

</td>
<td style="width: 33.3112%; height: 21px;">用户ID</td>
</tr>
</tbody>
</table>

&nbsp;

### setSelfId()

* * *

作用：设置自己ID

<table style="border-collapse: collapse; width: 99.9865%; height: 72px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">
<pre>$self_id</pre>
</td>
<td style="width: 33.3112%; height: 51px;">

3451709080

</td>
<td style="width: 33.3112%; height: 51px;">自己ID</td>
</tr>
</tbody>
</table>

&nbsp;

### setGroupId()

* * *

作用：设置群号

<table style="border-collapse: collapse; width: 99.9865%; height: 72px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">
<pre>$self_id</pre>
</td>
<td style="width: 33.3112%; height: 51px;">

3451709080

</td>
<td style="width: 33.3112%; height: 51px;">自己ID</td>
</tr>
</tbody>
</table>

&nbsp;

### setCard()

* * *

作用：设置卡片消息为

<table style="border-collapse: collapse; width: 99.9865%; height: 197px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 176px;">
<td style="width: 33.3112%; height: 176px;">
<pre>$card</pre>
</td>
<td style="width: 33.3112%; height: 176px;">

3451709080

</td>
<td style="width: 33.3112%; height: 176px;">&lt;?xml version='1.0' encoding='UTF-8' standalone='yes' ?&gt;&lt;msg serviceID="1" templateID="123" action="web" brief="公安局的分享" sourceMsgId="0" url="http://liflag.cn" flag="0" adverSign="0" multiMsgFlag="0"&gt;&lt;item layout="2" action_type="0" advertiser_id="0" aid="0" dest_type="0" product_type="0"&gt;&lt;picture cover="http://p.qpic.cn/qqshare/0/0bbf35a703b29c86d989636509d5d1ca/0" w="0" h="0" /&gt;&lt;title&gt;公安局已加入该群&lt;/title&gt;&lt;summary&gt;公安局已开始监控聊天&lt;/summary&gt;&lt;/item&gt;&lt;source name="刑警已介入" icon="" action="" appid="0" /&gt;&lt;/msg&gt;</td>
</tr>
</tbody>
</table>

&nbsp;

### setMessageId()

* * *

作用：设置消息ID为

<table style="border-collapse: collapse; width: 99.9865%; height: 57px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 36px;">
<td style="width: 33.3112%; height: 36px;">
<pre>$message_id</pre>
</td>
<td style="width: 33.3112%; height: 36px;">

4846451

</td>
<td style="width: 33.3112%; height: 36px;">消息ID</td>
</tr>
</tbody>
</table>

&nbsp;

## 使用频率较高的方法

* * *

&nbsp;

### sendPrivateMsg($userId, $message)

* * *

作用：发送私信信息

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$userId</td>
<td style="width: 33.3112%; height: 51px;">

3451709080

</td>
<td style="width: 33.3112%; height: 51px;">对方的QQ</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$message</td>
<td style="width: 33.3112%; height: 51px;">

你太帅拉

</td>
<td style="width: 33.3112%; height: 51px;">发送的信息</td>
</tr>
</tbody>
</table>

&nbsp;

### sendGroupMsg($groupId, $message)

* * *

作用：发送群组信息

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

783742193

</td>
<td style="width: 33.3112%; height: 51px;">群号</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$message</td>
<td style="width: 33.3112%; height: 51px;">

老嘤太帅拉

</td>
<td style="width: 33.3112%; height: 51px;">发送的信息</td>
</tr>
</tbody>
</table>
> 发送到群组需要在`Config.json`中启用！

&nbsp;

### deleteMsg($messageId)

* * *

作用：撤回消息

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$messageId</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">消息ID</td>
</tr>
</tbody>
</table>

&nbsp;

### getMassageInfo（$message_id）

* * *

作用:获取消息信息

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$message_id</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">消息ID</td>
</tr>
</tbody>
</table>

&nbsp;

### getImgInfo（$imgName）

* * *

作用:获取图片信息

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$imgName</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">POST图片地址</td>
</tr>
</tbody>
</table>

&nbsp;

### kickGroupUser($groupId,$userId,$rejectAddRequest)

* * *

作用:在指定群内踢出成员

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

123456789

</td>
<td style="width: 33.3112%; height: 51px;">群号码</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$userId</td>
<td style="width: 33.3112%; height: 51px;">

835201983

</td>
<td style="width: 33.3112%; height: 51px;">需要踢出的QQ号</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$rejectAddRequest</td>
<td style="width: 33.3112%; height: 51px;">

默认false，打开则为true

</td>
<td style="width: 33.3112%; height: 51px;">是否拒绝入群</td>
</tr>
</tbody>
</table>

&nbsp;

### banGroupUser($groupId,$userId,$banTime)

* * *

作用:在指定群禁言成员

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

123456789

</td>
<td style="width: 33.3112%; height: 51px;">群号码</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$userId</td>
<td style="width: 33.3112%; height: 51px;">

835201983

</td>
<td style="width: 33.3112%; height: 51px;">需要禁言的QQ号</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$banTime</td>
<td style="width: 33.3112%; height: 51px;">

禁言时长，单位秒，0 表示取消禁言

</td>
<td style="width: 33.3112%; height: 51px;">禁言时间</td>
</tr>
</tbody>
</table>

&nbsp;

### banAnonymousUser($groupId,$userId,$userFlag,$banTime)

* * *

作用:群组匿名用户禁言

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

123456789

</td>
<td style="width: 33.3112%; height: 51px;">群号码</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$userId</td>
<td style="width: 33.3112%; height: 51px;">

835201983

</td>
<td style="width: 33.3112%; height: 51px;">需要禁言的QQ号</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$userFlag</td>
<td style="width: 33.3112%; height: 51px;">

可选，要禁言的匿名用户的 flag（需从群消息上报的数据中获得）

</td>
<td style="width: 33.3112%; height: 51px;">匿名用户选择</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$banTime</td>
<td style="width: 33.3112%; height: 51px;">

禁言时长，单位秒，0 表示取消禁言

</td>
<td style="width: 33.3112%; height: 51px;">禁言时间</td>
</tr>
</tbody>
</table>

&nbsp;

### setWholeBan($groupId,$enable)

* * *

作用:全体禁言

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

123456789

</td>
<td style="width: 33.3112%; height: 51px;">需要禁言的群号码</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$enable</td>
<td style="width: 33.3112%; height: 51px;">

默认为ture开启，关闭则填false

</td>
<td style="width: 33.3112%; height: 51px;">是否禁言</td>
</tr>
</tbody>
</table>

&nbsp;

### setGroupAdmin($groupId,$userId,$enable)

* * *

作用:设置管理员

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

123456789

</td>
<td style="width: 33.3112%; height: 51px;">群号码</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$userId</td>
<td style="width: 33.3112%; height: 51px;">

835201983

</td>
<td style="width: 33.3112%; height: 51px;">需要设置管理的QQ号</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$enable</td>
<td style="width: 33.3112%; height: 51px;">

true 为设置，false 为取消

</td>
<td style="width: 33.3112%; height: 51px;">是否设置</td>
</tr>
</tbody>
</table>

&nbsp;

### setUserCard($groupId,$userId,$card)

* * *

作用:设置群名片

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

123456789

</td>
<td style="width: 33.3112%; height: 51px;">群号码</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$userId</td>
<td style="width: 33.3112%; height: 51px;">

835201983

</td>
<td style="width: 33.3112%; height: 51px;">需要设置名片的QQ号</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$card</td>
<td style="width: 33.3112%; height: 51px;">

群名片内容，不填或空字符串表示删除群名片

</td>
<td style="width: 33.3112%; height: 51px;">名片内容</td>
</tr>
</tbody>
</table>

&nbsp;

### setGroupName($groupId,$groupName)

* * *

作用:设置群名称

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

123456789

</td>
<td style="width: 33.3112%; height: 51px;">需要设置的群号码</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupName</td>
<td style="width: 33.3112%; height: 51px;">

默认为ture开启，关闭则填false

</td>
<td style="width: 33.3112%; height: 51px;">是否禁言</td>
</tr>
</tbody>
</table>

&nbsp;

### leaveGroup($groupId,$isDismiss)

* * *

作用:退出群聊

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

123456789

</td>
<td style="width: 33.3112%; height: 51px;">需要设置的群号码</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$isDismiss</td>
<td style="width: 33.3112%; height: 51px;">

true

</td>
<td style="width: 33.3112%; height: 51px;">是否解散，如果登录号是群主，则仅在此项为 true 时能够解散</td>
</tr>
</tbody>
</table>

&nbsp;

### setSpecialTitle($groupId,$userId,$special_title,$duration)

* * *

作用:设置头衔

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

123456789

</td>
<td style="width: 33.3112%; height: 51px;">群号</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$userId</td>
<td style="width: 33.3112%; height: 51px;">

835201983

</td>
<td style="width: 33.3112%; height: 51px;">需要设置头衔的QQ号</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$special_title</td>
<td style="width: 33.3112%; height: 51px;">

玖逸

</td>
<td style="width: 33.3112%; height: 51px;">专属头衔，不填或空字符串表示删除专属头衔</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$duration</td>
<td style="width: 33.3112%; height: 51px;">

-1

</td>
<td style="width: 33.3112%; height: 51px;">专属头衔有效期，单位秒，-1 表示永久，不过此项似乎没有效果，可能是只有某些特殊的时间长度有效，有待测试</td>
</tr>
</tbody>
</table>

&nbsp;

### setFriendAddRequest($flag,$approve,$remark)

* * *

作用:处理加好友请求

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$flag</td>
<td style="width: 33.3112%; height: 51px;">

无

</td>
<td style="width: 33.3112%; height: 51px;">加好友请求的 flag（需从上报的数据中获得）</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$approve</td>
<td style="width: 33.3112%; height: 51px;">

true/false

</td>
<td style="width: 33.3112%; height: 51px;">是否同意请求</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$remark</td>
<td style="width: 33.3112%; height: 51px;">

牛马

</td>
<td style="width: 33.3112%; height: 51px;">添加后的好友备注（仅在同意时有效）</td>
</tr>
</tbody>
</table>

&nbsp;

### setGroupAddRequest($flag,$type,$approve,$reason)

* * *

处理加群请求/邀请

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$flag</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">加群请求的 flag（需从上报的数据中获得）</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$type</td>
<td style="width: 33.3112%; height: 51px;">

add/invite

</td>
<td style="width: 33.3112%; height: 51px;">add 或 invite，请求类型（需要和上报消息中的 sub_type 字段相符）</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$approve</td>
<td style="width: 33.3112%; height: 51px;">

true/false

</td>
<td style="width: 33.3112%; height: 51px;">是否同意请求／邀请</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$reason</td>
<td style="width: 33.3112%; height: 51px;">

老嘤太帅拉

</td>
<td style="width: 33.3112%; height: 51px;">拒绝理由（仅在拒绝时有效）</td>
</tr>
</tbody>
</table>

&nbsp;

### getLoginInfo()

* * *

作用:获取账号信息

无需传入参数，返回QQ号和昵称

&nbsp;

### getQidianLoginInfo()

* * *

作用:获取企点账号信息

无需传入参数，返回信息

&nbsp;

### getStrangerInfo($userId,$noCache)

* * *

作用:获取陌生人信息

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$userId</td>
<td style="width: 33.3112%; height: 51px;">

123456789

</td>
<td style="width: 33.3112%; height: 51px;">QQ号</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$noCache</td>
<td style="width: 33.3112%; height: 51px;">

true/false

</td>
<td style="width: 33.3112%; height: 51px;">是否不使用缓存（使用缓存可能更新不及时，但响应更快）</td>
</tr>
</tbody>
</table>

&nbsp;

### getFriendList()

* * *

作用:获取好友列表

无需传入参数，返回json数据

返回json介绍:user_id为QQ号，nickname为昵称，remark为备注

&nbsp;

### deleteFriend($userId)

* * *

作用:删除好友

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$userId</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">需要删除的QQ</td>
</tr>
</tbody>
</table>

&nbsp;

### getGroupInfo($groupId,$noCache)

* * *

作用:获取群信息

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

123456789

</td>
<td style="width: 33.3112%; height: 51px;">群号</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$noCache</td>
<td style="width: 33.3112%; height: 51px;">

true/false

</td>
<td style="width: 33.3112%; height: 51px;">是否不使用缓存（使用缓存可能更新不及时，但响应更快）</td>
</tr>
</tbody>
</table>

&nbsp;

### getGroupList()

* * *

作用:获取群列表

无需传入参数，返回json数据

返回json介绍:group_id为群号，group_name为群名称

&nbsp;

### getGroupMemberList($groupId)

* * *

作用:获取群成员列表

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">需要获取的群号</td>
</tr>
</tbody>
</table>

&nbsp;

### canSendImg()

* * *

作用:检查是否可以发送图片

无需传入参数，返回yes或no

&nbsp;

### canSendRecord()

* * *

作用:检查是否可以发送语音

无需传入参数，返回yes或no

&nbsp;

### getVersionInfo()

* * *

&nbsp;

作用:获取版本信息

无需传入参数，返回CQ及插件信息

&nbsp;

### restartBot()

* * *

&nbsp;

作用:重启GO-CQHTTP

参数:delay 要延迟的毫秒数, 如果默认情况下无法重启, 可以尝试设置延迟为 2000 左右

&nbsp;

### cleanCache()

* * *

&nbsp;

作用:清理缓存

无需传入参数，清理缓存

&nbsp;

### setGroupPortrait($groupId,$filePath,$Cache)

* * *

&nbsp;

作用:设置群头像

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

无

</td>
<td style="width: 33.3112%; height: 51px;">需要设置的群号</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$filePath</td>
<td style="width: 33.3112%; height: 51px;">

无

</td>
<td style="width: 33.3112%; height: 51px;">图片文件名</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$Cache</td>
<td style="width: 33.3112%; height: 51px;">

1/0，1表示使用，0表示不使用

</td>
<td style="width: 33.3112%; height: 51px;">是否使用已缓存的文件</td>
</tr>
</tbody>
</table>

&nbsp;

### getWordSlices($content)

* * *

作用:获取中文分词

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$content</td>
<td style="width: 33.3112%; height: 51px;">

老嘤太帅了吧卧槽

</td>
<td style="width: 33.3112%; height: 51px;">内容</td>
</tr>
</tbody>
</table>

&nbsp;

### ocrImg($image)

* * *

作用:图片OCR

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$image</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">图片ID</td>
</tr>
</tbody>
</table>

&nbsp;

### handleQuickOperation($context,$operation)

* * *

作用:对事件执行快速操作

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$context</td>
<td style="width: 33.3112%; height: 51px;">

无

</td>
<td style="width: 33.3112%; height: 51px;">事件上报的数据对象</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$operation</td>
<td style="width: 33.3112%; height: 51px;">

true/false

</td>
<td style="width: 33.3112%; height: 51px;">快速操作对象，例如 {"ban": true, "reply": "老嘤太帅了，妒忌死了"}</td>
</tr>
</tbody>
</table>

&nbsp;

### getGroupSystemMsg()

* * *

作用:获取群系统消息

无需传入参数，返回系统信息

&nbsp;

### getVipInfo($userId)

* * *

&nbsp;

作用:获取会员信息(暂不可用)

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$userId</td>
<td style="width: 33.3112%; height: 51px;">

835201983

</td>
<td style="width: 33.3112%; height: 51px;">需要获取的QQ号</td>
</tr>
</tbody>
</table>

&nbsp;

### uploadGroupFile($groupId,$filePath,$fileName,$dirId)

* * *

作用:上传文件

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

123456789

</td>
<td style="width: 33.3112%; height: 51px;">群号</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$filePath</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">本地文件路径</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$fileName</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">储存名称</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$dirId</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">父目录ID</td>
</tr>
</tbody>
</table>

&nbsp;

### getGroupFileInfo($groupId)

* * *

作用:获取群文件系统信息

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">群号</td>
</tr>
</tbody>
</table>

&nbsp;

### getGroupFileList($groupId)

* * *

作用:取文件目录列表

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">群号</td>
</tr>
</tbody>
</table>

&nbsp;

### getGroupFolderList($groupId,$folderId)

* * *

作用:获取群子目录列表

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">群号</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$folderId</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">文件夹ID</td>
</tr>
</tbody>
</table>

&nbsp;

### getStatus()

* * *

作用:获取状态

无需传入参数，直接返回状态

&nbsp;

### getGroupAtAllRemain($groupId)

* * *

作用:获取剩余艾特全体次数

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">群号</td>
</tr>
</tbody>
</table>

&nbsp;

### sendGroupNotice($groupId,$content,$image)

* * *

作用:发送公告

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$groupId</td>
<td style="width: 33.3112%; height: 51px;">

123456789

</td>
<td style="width: 33.3112%; height: 51px;">群号</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$content</td>
<td style="width: 33.3112%; height: 51px;">

老嘤好帅啊卧槽

</td>
<td style="width: 33.3112%; height: 51px;">内容</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$image</td>
<td style="width: 33.3112%; height: 51px;">

无

</td>
<td style="width: 33.3112%; height: 51px;">图片路径(可选)</td>
</tr>
</tbody>
</table>

&nbsp;

### reloadEventFilter($file)

* * *

作用:重载事件过滤器

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$file</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">事件过滤器文件</td>
</tr>
</tbody>
</table>

&nbsp;

### downloadFile($url,$threadCount,$headers)

* * *

作用:下载文件

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$url</td>
<td style="width: 33.3112%; height: 51px;">

http://www.baidu.com/

</td>
<td style="width: 33.3112%; height: 51px;">链接地址</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$threadCount</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">下载线程数</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$headers</td>
<td style="width: 33.3112%; height: 51px;">

User-Agent=YOUR_UA[\r\n]Referer=https://www.baidu.com

</td>
<td style="width: 33.3112%; height: 51px;">自定义请求头</td>
</tr>
</tbody>
</table>

&nbsp;

### getOnlineClients($noCache)

* * *

作用:获取当前账号在线客户端

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$noCache</td>
<td style="width: 33.3112%; height: 51px;">

true/false

</td>
<td style="width: 33.3112%; height: 51px;">是否不使用缓存（使用缓存可能更新不及时，但响应更快）</td>
</tr>
</tbody>
</table>

&nbsp;

### setEssenceMsg($messageId)

* * *

作用:设置精华消息

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$message_id</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">消息ID</td>
</tr>
</tbody>
</table>

&nbsp;

### deleteEssenceMsg($messageId)

* * *

作用:删除精华消息

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$message_id</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">消息ID</td>
</tr>
</tbody>
</table>

&nbsp;

### checkUrlSafely($url)

* * *

作用:检查连接安全性

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$url</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">需要检查的链接</td>
</tr>
</tbody>
</table>

&nbsp;

### getModelShow($model)

* * *

作用:获取机型

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$model</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">机型名称</td>
</tr>
</tbody>
</table>

&nbsp;

### setModelShow($model,$modelShow)

* * *

作用:设置在线机型

<table style="border-collapse: collapse; width: 99.9865%; height: 123px;" border="1">
<tbody>
<tr style="height: 21px;">
<td style="width: 33.3112%; height: 21px;">传入参数</td>
<td style="width: 33.3112%; height: 21px;">参数示例</td>
<td style="width: 33.3112%; height: 21px;">参数说明</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$model</td>
<td style="width: 33.3112%; height: 51px;">

true/false

</td>
<td style="width: 33.3112%; height: 51px;">机型名称</td>
</tr>
<tr style="height: 51px;">
<td style="width: 33.3112%; height: 51px;">$modelShow</td>
<td style="width: 33.3112%; height: 51px;">

暂无

</td>
<td style="width: 33.3112%; height: 51px;">-</td>
</tr>
</tbody>
</table>