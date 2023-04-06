The following is a case study of a specific user in actual use

# Application Cases
The backend system of medical related startup companies. The following two figures show the evolution process of the mainstream process:

The initial mainstream process
![main flow1](https://static.oschina.net/uploads/space/2017/0427/181805_lL1U_2915750.png)

The latest mainstream process

![main flow2](https://static.oschina.net/uploads/space/2017/0427/181932_OpWD_2915750.png)

## A simple sample model
![uc1](https://static.oschina.net/uploads/space/2017/0427/181944_FUrQ_2915750.png)

## Diagram reference within model
You can refer to another diagram within one model

### Parant diagram
![entry](https://static.oschina.net/uploads/space/2017/0427/181932_OpWD_2915750.png)

### Sub diagram 1
![biz](https://static.oschina.net/uploads/space/2017/0427/181952_P7uy_2915750.png)

Configure of reference

![assign](https://oscimg.oschina.net/oscnet/up-12ae857686a74bfdfddface10ad9e992152.png)

### Sub diagram 2
![resp](https://static.oschina.net/uploads/space/2017/0427/182000_EhrV_2915750.png)

Configure of reference

![assign](https://oscimg.oschina.net/oscnet/up-01604021ed35b49e125281d786b89fd4a9a.png)

## Diagram reference accross models
This is a user created method, and the editor currently supports referencing different model files. Place here as an example of how easily user can customize with the tool

The main and sub diagram are combined in different files through a general dispatcher

### Case 1
![uc1](https://oscimg.oschina.net/oscnet/up-d10d64f28d077abb3b090b5527cf5ba1937.png)

### Case 2
![uc2](https://oscimg.oschina.net/oscnet/up-80b991b1d93da6aae7714479f99125af312.png)

# User feedback
## Role of the tool
If the system is viewed as a person, then Xunit can be used to build a person's skeleton.

### Example

Taking a certain service system as an example, Xross Unit Editor can do all of the work, from the service portal, to the distribution of services, and to the business logic segmentation of each service.

* The service functions of the entire system are clear and clear
* The business logic is clear at a glance, making it easy to locate business nodes and adjust business logic
* Can quickly locate each function point, greatly facilitating subsequent maintenance

## Roast
Xunit's graphical editor has met the needs of development, but for lazy people, they always pursue a more lazy way, so we still need to roast about the editor

* Firstly, as shown in the above figure, it cannot be zoomed in or out (the new version already supports it and provides a bird's-eye view function)
* Secondly, Xunits cannot be split into multiple small Xunits, and you need to write your own Processor to handle them additionally (the new version already has built-in recognition and referencing of external modules)
* Each component cannot be reused by copying and pasting
* There is no search function.