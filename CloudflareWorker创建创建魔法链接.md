## 创建自己的 cloudflare 的 worker （这是免费的）
首先打开这个网页，然后登录一下，没用登录就注册一下，只需要一个邮箱就可以了，什么邮箱都可以，页面是英语的，但是不会还有人不会用翻译软件吧！
~~~
https://workers.cloudflare.com/
~~~
登录完之后
![9](https://github.com/jianjianai/NewBingGoGo-Web/assets/59829816/8c81e2dd-023c-42fc-b015-a5f6d62fad29)
![10](https://github.com/jianjianai/NewBingGoGo-Web/assets/59829816/8ddcd5df-af2d-4015-9381-3ee322d10fbb)
![11](https://github.com/jianjianai/NewBingGoGo-Web/assets/59829816/1c854d80-37d1-48ed-9460-b5229ae01bf9)
把代码粘贴进去，代码在这 [worker.js](https://github.com/jianjianai/NewBingGoGo-Web/blob/master/cloudflareWorker.js)
![12](https://github.com/jianjianai/NewBingGoGo-Web/assets/59829816/f584b8d9-0d6f-446d-9191-6313e02ea5f0)
下面这张照片显示的就是你的魔法链接
![13](https://github.com/jianjianai/NewBingGoGo-Web/assets/59829816/fc0ec83e-2ae2-4a2c-961a-8000609dd540)

.workers.dev 结尾的域名在国内DNS被污染得很严重，甚至有些地区完全无法访问，建议绑定一个自己的域名，这样访问速度更快。当然你可以通过设置host文件解决这个问题，这里我就不细说了。

