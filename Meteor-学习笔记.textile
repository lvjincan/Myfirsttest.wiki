学习网站
www.meteor.com
docs.meteor.com
入门导游 https://www.meteor.com/install
为什么需要使用 Meteor http://wiki.dandascalescu.com/essays/why_meteor
Meteor 信息大集合 http://crater.io/
Meteor 里面最常用的 Package 介绍大集合 https://gentlenode.com/journal/meteor-22-the-best-meteor-packages-you-must-know-to-code-faster-than-ever/52
node.js上最新HTML5开发框架-Meteor
https://www.meteor.com
https://github.com/meteor/meteor


学习meteor步骤整理
1、安装： curl https://install.meteor.com | sh
2、创建应用命令： Meteor create 应用名称
3、编译运行：meteor 回车
4、添加代码包：meteor add bootstrap - version 1.0.1
meteor add coffeescript 
meteor remove coffeescript
--meteor add underscore
meteor twbs:bootstrap -version 3.3.2
5、目录结构
client 客户端程序
client/templates/applications
client/templates/posts
client/templates/includes
server 服务器端程序
public 存储
lib
6、加载中的图标插件：meteor add sacha:spin
7、地址重写:meteor add iron:router
8、Browser console 
  Session.set(‘pageTitle’,’zhangsan’)
  Session.get(‘pageTitle’)
  Tracker.autorun(function(){console.log(‘log…’ + Session.get(‘ax’)) })
9、用户meteor add ian:accounts-ui-bootstrap-3
     meteor add accounts-password
10、meteor remove insecure   如下:添加安全检查 
meteor add audit argument-checks
   meteor remove autopublish

11、Allow Deny 用户权限设置放在lib目录下
12、错误提示 throwError("我就是一个错误!"); client/helper／errors.js includes/errors.html,errors.js 
13、创建Meteor Package  我们创建一个模版，可用于快速添加所有相关目录
meteor create --package cecelialv:standupdir
14、block on the package steps 
15、meteor 7大原则
    1）Data on the wire －－websocket 传输数据
    2）One language －－ javascript
    3）database anywhere －客户端minimongo；服务器端 mongo
    4）FullStack Reactivity 全栈随动：所有文字数据都是变的，当一个东西改变的时候；我在定义的时候定义清楚依赖，所有客户端会根据这个依赖自己变。第二个客户端会随着第一个客户端的改变而变的一直
    5）embrace the ecosystem 开源框架可以支持多种端系统;拥抱互联网App 
    6）Simplicity equals Productivity 简单及高效
    7）Latency Compensation 延迟补偿 客户端miniMongo先加数据，然后底层mongo自己通讯完成添加
 16、meteor  create --list 
   meteor create --example  leadboard todos
17、mongoDb 
db.stocks.find().sort( { ticker: 1, date: -1 } ).limit(100)
db.healthdatas.find().sort( { createdAt: －1, _id: -1 } ).limit(10)
