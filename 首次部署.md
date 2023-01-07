# 前期准备
### 小程序帐号
- [ ] 在[微信公众平台](https://mp.weixin.qq.com/)（ https://mp.weixin.qq.com/ ）注册小程序账号
- [ ] 挑选并设置好小程序名称及LOGO
- [ ] 记录下小程序的小程序的AppID、AppSecret（如下图）

<img src="https://user-images.githubusercontent.com/8966971/211134514-82f34f75-2a09-43b0-8f8b-93391da2574b.png" height = "300" />

### Laf云帐号
- [ ] 在[Laf云开发](https://console.lafyun.com/)（ https://console.lafyun.com/ ）注册Laf云账号

### 软件安装
- [ ] 下载并安装[微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html)稳定版（ https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html ）
- [ ] 下载并安装[Nodejs 18.x](https://nodejs.org/zh-cn/download/)（ https://nodejs.org/zh-cn/download/ ），安装时注意要选上**Add to PATH**（如下图）

<img src="https://user-images.githubusercontent.com/8966971/211130320-84f27449-55e6-45fc-9674-beb127d08883.png" height = "300" />

### 代码准备
- [ ] 进入[Releases页面](https://github.com/Zing22/zhongdamaopu/releases)，下载最新版本的的`Source code(zip)`、以及`zhongdamaopu_xxxx.lapp`文件
- [ ] 解压`Source code(zip)`，替换`initDatabase/系统`中的图片（稍后再换也行）

# 后台部署

### 创建Laf App
- [ ] 打开Laf控制台，登录后点击右上角“新建”，创建一个**空应用**
- [ ] 在新建应用的最右边，点击“更多->导入应用”，选择刚下载的`zhongdamaopu_xxxx.lapp`文件
- [ ] 点击“开发”，进入到**Laf后台**，记录下正中间的“服务地址”（形如`https://y37csk.lafyun.com:443`）

期望：在**Laf后台**，点击“云函数”后，可以看到一系列云函数列表

### 上传文件
- [ ] 在**Laf后台**，点击“文件管理”，编辑已有的文件桶容量，直接拉满
- [ ] 点击文件桶的“管理文件”，将`initDatabase/系统`文件夹上传上去
- [ ] 记录下OSS EndPoint

<img src="https://user-images.githubusercontent.com/8966971/211134269-d2bc570d-2704-4de1-bf76-174c692f0c53.png" height = "100" />

### 开放域名配置
- [ ] 打开[微信公众平台](https://mp.weixin.qq.com/)，进入“开发管理->开发设置”
- [ ] 按照下图修改服务器域名，填入你的**Laf服务地址**和**Laf OSS EndPoint**
<img src="https://user-images.githubusercontent.com/8966971/211135910-807cb5cd-f072-4b8d-b03e-a4bdf10825ef.png" height = "400" />

# 小程序部署

### 导入项目

- [ ] 在微信开发者工具中导入项目，并修改APPID为你注册的小程序

期望：开发工具中有三只跳动小猫的loading图像，则说明导入成功。

### 进入部署模式

- [ ] 开发者工具中，点击上方中间的“普通编译”（在编译键旁边），在下拉框中选择“部署指引”

期望：页面切换到**部署检测&指引**页，有多项自动检测的结果（应该都是未通过）。后续这个页面会帮助你检查部署情况，并自动化完成一些部署操作。

### 安装npm库

- [ ] 在开发者工具中，打开终端
- [ ] 输入命令`cd miniprogram`
- [ ] 输入命令`npm install`，等待安装完成后，会出现`node_modules`文件夹
- [ ] 点击上方栏“工具->构建npm”

<img src="https://user-images.githubusercontent.com/8966971/211134700-fea05b40-4834-4098-815e-17d9767ea51b.png" height = "300" />

### 修改config服务地址

- [ ] 打开`config.js`文件，修改`laf_url`和`laf_dev_url`为你的**Laf服务地址**
- [ ] 修改`use_private_tencent_cos`为`false`

注意：你只能修改**双引号内**的内容，并且不能删除已有项。一边修改一边保存，如果发现编译失败，则立刻撤销修改。

期望：部署检查的“第一步”、“第二步”通过。

### 修改后台配置

- [ ] 打开Laf后台，集合管理，app_secret
- [ ] 点击编辑，填入你的信息（参考下表的说明）

期望：部署检查的“第三步”通过。

<img src="https://user-images.githubusercontent.com/8966971/211138523-e6dc21c3-f670-4521-907f-9c232cc9c618.png" height = "300" />

#### 字段说明
|字段名|类型|说明|
|:----:|:----:|:----:|
|MP_APPID|string|你的小程序AppID|
|MP_SECRET|string|你的小程序AppSecret|
|LAF_PORT|int|Laf后台端口，默认为443|
|LAF_OSS_URL|string|Laf OSS EndPoint，去除https://前缀|
|LAF_BUCKET|string|Laf OSS 文件桶|
|OSS_SECRET_ID|string|腾讯云的SecretId，用Laf OSS就留空|
|OSS_SECRET_KEY|string|腾讯云的SecretKey，用Laf OSS就留空|

### 修改config文件

- [ ] 打开`config.js`文件，修改`science_imgs`等图片链接为你上传的图片链接

注意：图片链接一般组成是`OSS EndPoint`/`文件桶`/`文件路径`，例如`https://oss.lafyun.com/y37csy-cat/系统/菊花码.jpg`

期望：部署检查的“第四步”通过。

### 恢复普通编译

- [ ] 点击开发者工具上方，切换回“普通编译”

<img src="https://user-images.githubusercontent.com/8966971/211139641-9f456a94-b61a-4482-a73b-d107b6e247ee.png" height = "200" />

期望：首页三只跳动的小猫消失，显示“到尾了喵~”

# 下一步
恭喜，小程序的部署工作已完成！接下来可以进行：
1. 将中大猫谱改造成你们学校的猫谱：个性化修改
2. 了解功能使用：管理员文档
3. 发布上线