# NewBingGoGo-Web 快速入门
(这是简洁的文档，给高手看的。如果看不懂可以看详细教学)

## 部署 

### docker

这里有一个Dockerfile的例子，可以直接copy使用。

https://github.com/jianjianai/NewBingGoGo-Web-docker

### cloudflare

这是cloudflare worker代码，直接复制粘贴即可。

https://github.com/jianjianai/NewBingGoGo-Web/blob/master/cloudflareWorker.js

### 编译运行

安装所需工具和环境
~~~
sudo apt install git openjdk-17-jdk
~~~

下载源代码并编译运行
~~~
git clone https://github.com/jianjianai/NewBingGoGo-Web
cd NewBingGoGo-Web
./gradlew shadow
java -jar ./build/libs/NewBingGoGo-web-1.0-SNAPSHOT-all.jar 80
~~~

## 配置文件

### java
Cookies.yml 按照格式添加cookie即可。
~~~ yaml
cookies: 
    ...
    - _U=1w7djTOUYWY2_bME6URBm5Jo.....
    ...
~~~

### cloudflareWorker.js
第一行的cookies变量
~~~ javascript
let cookies = [
    ...,
    "_U=1w7djTOUYWY2_bME6URBm5Jo.....",
    ...
]
~~~



