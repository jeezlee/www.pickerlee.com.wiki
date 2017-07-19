# 个人简历

## 联系方式

+ 手机：18217710741
+ Email：450994392@qq.com


## 个人信息

+ 李俊峰/男/1990
+ 本科/沈阳师范大学计算机系
+ 工作时间：5年（2年`ASP.NET` & 3年`web`）
+ Github：[https://github.com/jeezlee](https://github.com/jeezlee)
+ 技术博客：[https://github.com/jeezlee/www.pickerlee.com/wiki](https://github.com/jeezlee/www.pickerlee.com/wiki)
+ 期望职位：Web攻城狮、Node.js攻城狮

## 开源项目

因为也没推广，所以也没多少 star

### VPN用户管理系统
1. [Web端 https://github.com/jeezlee/king-in-the-shadow-client](https://github.com/jeezlee/king-in-the-shadow-client)
2. [后端接口 https://github.com/jeezlee/king-in-the-shadow-server](https://github.com/jeezlee/king-in-the-shadow-server)
3. [相关的bash脚本 https://github.com/jeezlee/shadowrocks](https://github.com/jeezlee/shadowrocks)

### 获取微信签名服务

[https://github.com/jeezlee/wechat-signature-server](https://github.com/jeezlee/wechat-signature-server)

### react-contentEditable-component

> React Compenent for a div with contentEditable = "true"

[https://github.com/jeezlee/react-contenteditable](https://github.com/jeezlee/react-contenteditable)


## 工作经历

### 杭州数云科技有限公司（2016年3月至今，目前在职）

在数云参与的项目应该有10几个，有很多是作为技术支持参与2-3个迭代（优化 & 赶进度），以下只列出几个主要的项目。

#### 凌致导购系统

技术栈：ES6 + React + Redux + Webpack + Babel + WebSocket

负责系统搭建以及大部分开发工作，另外还有一个新手参与（没错，带新人）。该系统为凌致客服人员提供在微信浏览器中与微信用户互动的能力，主要包括即时聊天、为用户打标签、商品推荐等功能。

该项目的主要难点在于移动端`WebApp`的用户体验，主要体现在聊天功能上。可以想象原生微信的聊天功能，包括但不限于文字、emoji表情（仅实现了基础表情库）、图片、语音等功能。
1. 因为聊天记录不像原生APP可以客户端存储，所以都是通过下拉加载之前对话消息的方式实现，当请求到对话消息后需要在DOM顶端插入，同时还需要控制滚动条的位置，当存在图片消息时需要为监听图片的`onload`事件，图片加载完之后需要重新计算滚动条的位置，为此我们引入了`iScroll`插件。
2. 语音功能实现了与微信语音一致的用户操作，即长按“话筒”按钮开始录音，松手发送语音，如果想放弃这段语音只需按住不放且手指向上滑动即可。不过可惜的是由于后台对于语音功能很难做到实时（需要同步下载语音资源并做格式转化）最后前端屏蔽了该功能。


#### 微信CRM系统

由于我进入公司时就被安排在微信CRM团队做前端项目的负责人，所以在2016年主要的工作也是围绕于此。

微信CRM系统主要分3个项目：

1. 微信CRM（PC端）

技术栈：ES6 + Angular 1 + [ccms-components(公司实现的一套ng1组件库)](https://github.com/ShuyunFF2E/ccms-components) + Webpack + Babel

该项目主要包括粉丝（以下所说粉丝均表示关注卖家微信公众号的微信用户）管理、微信群发、微推送、微互动（关注公众号/签到/绑定手机号/购买商品/评价商品/分享商品 后会有积分或红包返利）、素材管理（微信素材/系统素材）、微信模板消息、微信发红包等功能。

2. 微信CRM - 运营管理系统

技术栈：ES6 + Angular 1 + [ccms-components](https://github.com/ShuyunFF2E/ccms-components) + Webpack + Babel

该项目为公司运营人员使用，监测微信CRM系统的使用情况。

有个微信小城程序的版本，由于`https`机制的问题（运维没时间处理）目前只有测试版，且只有`iOS`系统能访问。

3. 微信CRM（H5）

技术栈：ES6 + React + Redux + Webpack + Babel

该项目的用户群为微信用户，即消费`微信CRM（PC端）`系统所产生的内容。

4. epassport

技术栈：ES6 + Angular 2 + TypeScript + Webpack + Babel

5. boss系统（运营管理系统）

技术栈：ES6 + React + meng(同事实现的一个类redux库) + Antd + Webpack + Babel

6. dragon?

该项目在于为企业用户做项目快速实施，即以可视化的方式构建一个完整项目。目前仅实现了简单的页面生成功能，由于负责企业项目的领导换人所以这个项目也暂时搁浅了。之所以说这个项目是因为与你们团队现在在做的 Engine 库有一点关联。

项目地址：
1. [https://github.com/ShuyunFF2E/dragon-bone](https://github.com/ShuyunFF2E/dragon-bone)
2. [https://github.com/ShuyunFF2E/dragon-pond](https://github.com/ShuyunFF2E/dragon-pond)
3. [https://github.com/ShuyunFF2E/dragon-painter](https://github.com/ShuyunFF2E/dragon-painter)


### 上海满翼信息科技有限公司（2014年6月 - 2016年3月）

+ 职位：Web主管

主要负责：
1. 系统架构搭建
2. 核心业务开发
3. code review
4. 招人 & 培训


### 上海神机软件有限公司（2014年6月 - 2014年5月）

+ 职位：软件工程师（ASP.NET）

1. 负责大庆炼化造价管理系统的后期开发和维护
2. 负责招投标系统工作流模块的开发
3. 负责BIM项目及客户门户网站的开发


## 自我评价

+ 有技术理想
+ 有担当
+ 对自己的技术水平有信心
