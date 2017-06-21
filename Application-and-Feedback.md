以下是一个具体用户在实际使用中的案例

# 应用案例

## 简单模型
![uc1](https://github.com/hejiehui/xUnit/blob/master/doc/uc1.png)

## 同一模型文件案例
同一文件内部可以实现主图和子图引用

### 主图
![entry](https://github.com/hejiehui/xUnit/blob/master/doc/uc_entry.png)

### 子图1
![biz](https://github.com/hejiehui/xUnit/blob/master/doc/uc_biz.png)
![assign](https://github.com/hejiehui/xUnit/blob/master/doc/us_biz_assign.png)

### 子图2
![resp](https://github.com/hejiehui/xUnit/blob/master/doc/uc_response.png)
![assign](https://github.com/hejiehui/xUnit/blob/master/doc/uc_response_assign.png)

## 不同文件文件案例
这个是用户自创的方式，目前的编辑器依据缺省支持
主图和子图在不同文件，通过通用的dispatcher来实现结合

### 案例1
![uc1](https://github.com/hejiehui/xUnit/blob/master/doc/uc_user_ref.png)

### 案例2
![uc2](https://github.com/hejiehui/xUnit/blob/master/doc/uc_station_ref.png)

# 使用反馈