### 前言

> 本示例将带您从零开发机器人插件    
> 利用 “复读机” 这个小插件，带您了解如何使用JCQ实现功能！    
> JCQ-CoolQ类库的API文档(JavaDoc)：[http://sobte.gitee.io/jcq-wiki/](http://sobte.gitee.io/jcq-wiki/)

### 开发环境
- JDK 1.6 及以上
- Myeclipse、Eclipse、IntelliJ IDEA等 主流开发工具均可开发
- JCQ-CoolQ类库（尽量用最新版本）

### 运行环境

- JRE(JDK) 1.6 及以上， **必须使用32位JRE** ，原因：酷Q目前仅提供32位版本
- 酷Q Air(Pro) ，俩版本是功能上的支持
- [JCQ]开发工具插件

### 环境部署

1. 安装JDK(JRE)，32位，[官方地址](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
2. 下载酷Q解压并安装，[Air(免费版)](https://cqp.cc/t/23253)，[Pro（收费版）](https://cqp.cc/t/14901)
3. 下载[[JCQ]开发工具](https://cqp.cc/t/37318)，并将 com.sobte.cqp.jcq.cpk 部署到酷Q目录下的app目录
4. 启动酷Q，按以下步骤依次点击，浮游窗->右键->应用->应用管理->[JCQ] 开发工具->启用，提示权限警告忽然全部同意即可
5. 浮游窗->右键->日志，查看日志检查环境是否部署安装完成，如显示：Java虚拟机构建成功！，及代表JRE环境都安装成功
6. JCQ采用JNI方式加载JVM，可能会出现JVM加载失败，多半缺失VC运行环境，下载安装即可（已安装无需安装），[官方地址](https://www.microsoft.com/en-us/download/details.aspx?id=5555)
7. 出错请按日志提示操作，若还不能正确安装环境，点击加入：[[JCQ] 应用开发【427984429】](https://jq.qq.com/?_wv=1027&k=5Hp639D)，上述文件都可在群文件下载

### 项目开发（Demo）

> 导入项目Demo，Demo可在帖子附近中或群文件下载    
> Demo已经写好了基本代码和示例和注释，非常适合初学者    
> 帖子：[https://cqp.cc/t/37318](https://cqp.cc/t/37318)    

 **Myeclipse导入Demo，Maven Demo导入方法基本一致，第二步选择Maven项目即可** 
![Myeclipse导入](https://gitee.com/uploads/images/2018/0625/201656_7f3a8c41_1259987.png "Snipaste_2018-06-25_20-15-03.png")

 **IntelliJ IDEA导入Demo方式，Maven Demo，Myeclipse Demo都可导入** 
![IntelliJIDEA导入](https://gitee.com/uploads/images/2018/0625/203234_fbafab56_1259987.png "Snipaste_2018-06-25_20-30-04.png")

1. 打开 com.example.demo.json，修改应用名称，作者
```json  
{  
    "ret"        : 1,   // 返回码，固定为1
    "apiver"     : 9,   // Api版本，本SDK为9
    "name"       : "name",  // 应用的名称
    "version"    : "1.0.0",    // 应用文本版本号 例：1.0.0
    "version_id" : 1,        // 应用顺序版本（每次发布时至少+1）
    "author"     : "author",    // 应用作者
    //"path"       : "lib",    // 应用lib加载处，默认插件同名文件夹目录下lib文件夹，此目录可以填相对路径和绝对路径，相对：应用同名文件夹
    //"class"      : "com.example.Demo", // 应用加载主类，注意必须填写全类名，默认使用appid加载，如需使用则删除前面注释
    "description": "", // 应用描述
    "event"      : [],  //  事件列表，同一事件类型可重复定义（发布前请删除无用事件）
    "menu"       : [],  // 设置菜单
    "status"     : [],  // 悬浮窗状态 (暂无实际功能，后期加入)
    "auth"       : []   // 应用权限
}  
```
2. 本插件事件是通过主类加载的，需指定主类，Json中指定，如不指定，默认使用appid加载，加载时最后单词自动首字母大写  
3. 如需加载其他Jar包，注意Json中的Path地址
> 全局lib在JCQ根目录下，可以让所有的插件加载相同的jar        
> jar插件同名文件夹下创建lib，可以使用独立lib（可在json中修改此位置）      
> 优先级：独立lib > 全局lib > JCQ自带lib      
> 每个插件都是独立的，互不影响，各插件加载类时优先级越高的最先加载      
> 全局lib 和 独立lib 根据需求使用 注意类加载优先级
4. 找到AppInfo，将AppID修改[[appid]](https://d.cqp.me/Pro/%E5%BC%80%E5%8F%91/%E5%9F%BA%E7%A1%80%E4%BF%A1%E6%81%AF#appid)，将 com.example.demo.json 修改成 [[appid]](https://d.cqp.me/Pro/%E5%BC%80%E5%8F%91/%E5%9F%BA%E7%A1%80%E4%BF%A1%E6%81%AF#appid).json，打包后的jar，文件名为 [[appid]](https://d.cqp.me/Pro/%E5%BC%80%E5%8F%91/%E5%9F%BA%E7%A1%80%E4%BF%A1%E6%81%AF#appid).jar，[规范详情](https://d.cqp.me/Pro/%E5%BC%80%E5%8F%91/%E5%9F%BA%E7%A1%80%E4%BF%A1%E6%81%AF#appid)
5. 完成以上步骤后，在对应的事件中处理业务

例：修改 groupMsg(群消息事件) 中的代码
```java
 // 群消息事件，详情参考Demo中的主类
 public int groupMsg(int subType, int msgId, long fromGroup, long fromQQ, String fromAnonymous, String msg, int font) {
     // 以下是群消息要执行的代码
     CQ.sendGroupMsg(fromGroup, CC.at(fromQQ) + "你发送了这样的消息：" + msg + "\n来自Java插件");
     return MSG_IGNORE;
 }
```
6. 将代码打包成jar，maven命令：mvn package

 **Myeclipse导出jar**     
![Myeclipse导出](https://gitee.com/uploads/images/2018/0625/232709_5b4e7c0d_1259987.png "Snipaste_2018-06-25_23-25-59.png")        
![Myeclipse导出](https://gitee.com/uploads/images/2018/0625/232729_723dcecc_1259987.gif "GIF.gif")

 **IntelliJ IDEA导出，推荐使用Maven，直接命令导出即可**     
> IDEA导出Jar步骤过多，详情自行查阅资料        

7. 检查 [appid] 是否规范，3处appid要一致，[appid].json，[appid].jar，AppInfo中的 [appid]

### 部署项目

1. 将 [appid].json,[appid].jar文件放置到app目录中，目录：酷Q/app/com.sobte.cqp.jcq/app
2. 重启酷Q，浮游窗->昵称->快速重启，即可重启酷Q
3. 浮游窗->应用->[JCQ] 开发工具->管理，打开JCQ管理界面
4. 启用应用，和启用酷Q应用差不多，管理界面->应用->插件名->启用
5. 完成以上步骤无报错，则项目部署成功，如报错，请根据酷Q日志提示进行操作

### 测试成果

> 以上都完成后，打开QQ，向群内发消息进行测试，机器人则会回复刚刚的消息给你        
> 这就实现了 “复读机” 的效果，可自行修改业务代码        
> JCQ-CoolQ类库的API文档(JavaDoc)：[http://sobte.gitee.io/jcq-wiki/](http://sobte.gitee.io/jcq-wiki/)        
> 最后感谢选择JCQ，开始创作新生命吧，喵呜~