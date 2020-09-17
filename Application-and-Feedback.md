以下是一个具体用户在实际使用中的案例

# 应用案例
医疗相关创业公司的后台系统。下面两图显示了主流程的演化过程：

最初的主流程

![main flow1](https://static.oschina.net/uploads/space/2017/0427/181805_lL1U_2915750.png)

最新的主流程

![main flow2](https://static.oschina.net/uploads/space/2017/0427/181932_OpWD_2915750.png)

## 简单模型
![uc1](https://static.oschina.net/uploads/space/2017/0427/181944_FUrQ_2915750.png)

## 同一模型文件案例
同一文件内部可以实现主图和子图引用

### 主图
![entry](https://static.oschina.net/uploads/space/2017/0427/181932_OpWD_2915750.png)

### 子图1
![biz](https://static.oschina.net/uploads/space/2017/0427/181952_P7uy_2915750.png)

引用配置

![assign](https://oscimg.oschina.net/oscnet/up-12ae857686a74bfdfddface10ad9e992152.png)

### 子图2
![resp](https://static.oschina.net/uploads/space/2017/0427/182000_EhrV_2915750.png)

引用配置

![assign](https://oscimg.oschina.net/oscnet/up-01604021ed35b49e125281d786b89fd4a9a.png)

## 不同文件文件案例
这个是用户自创的方式，目前编辑器已经支持对不同模型文件的引用。放在这里作为用户自定义工作的一个示例

主图和子图在不同文件，通过通用的dispatcher来实现结合

### 案例1
![uc1](https://oscimg.oschina.net/oscnet/up-d10d64f28d077abb3b090b5527cf5ba1937.png)

### 案例2
![uc2](https://oscimg.oschina.net/oscnet/up-80b991b1d93da6aae7714479f99125af312.png)

# 使用反馈
这是用户的反馈信息

## 承担角色
如果将系统看一个人，那么可用Xunit来搭建人的骨架。

### 举例
以某服务系统为例，从服务总入口，到服务的分发，再到每个服务的业务逻辑切分都配置在Xunit

* 整个系统的服务功能清晰明了
* 业务逻辑一目了然，方便定位业务的节点，调整业务的逻辑
* 能快速定位到每个功能点，极大方便了后续的维护

## 吐槽
Xunit的图形化编辑器已经满足开发所需，但对于懒人来说，总是会追求更懒的方式，所以这里还是要吐槽一下编辑器
* 首先是如上图所示，不能放大缩小 （新版已经支持，并且提供鸟瞰功能）
* 其次是Xunit不能切分成多个小的Xunit，需要自己写Processor去额外处理 （新版已经内置了对外部模块的识别和引用）
* 每个元件不能通过复制粘贴来复用
* 没有搜索功能。
