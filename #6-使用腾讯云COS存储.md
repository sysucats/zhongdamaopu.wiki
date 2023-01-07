## 动机
目前（写于2023/1/7），Laf云的OSS文件管理页面并不易用，常见问题有：
1. 文件数量大时，前端列表无法加载出来
2. 私有部署需要占用双倍的硬盘空间，用作冗余备份

而使用腾讯云COS有以下好处：
1. 文件管理方便，稳定性比自建服务器高
2. 收费不贵，购买资源包每月5元以内
3. 有防盗链功能

进行下面步骤之前，请先完成“#2 首次部署”中的内容。

## 如何使用

### 注册帐号
- [ ] 打开腾讯云秘钥管理：https://console.cloud.tencent.com/cam/capi
- [ ] 使用“小程序公众号”登录（用QQ/微信也可以，自己记得就行）
- [ ] 创建秘钥，把`SecretId`、`SecretKey`记下来

### 创建COS桶
- [ ] 打开：https://console.cloud.tencent.com/cos/bucket?action=create
- [ ] 选离你近的地区、随便填桶名称、选“私有读写”
- [ ] 把请求域名记下来，例如下图：`maopu-1258586139.cos.ap-nanjing.myqcloud.com`
- [ ] 下一步，高级配置都不需要选，创建完成

<img src="https://user-images.githubusercontent.com/8966971/211142496-7e08ea8f-8bd4-4366-b05a-570ad3dbf278.png" height = "50" />

### 上传文件
- [ ] 打开COS后台：https://console.cloud.tencent.com/cos/bucket
- [ ] 将`initDatabase/系统`文件夹上传上去

### 修改配置

- [ ] 在Laf后台，集合管理，app_secret编辑
- [ ] 修改`LAF_`，`OSS_`开头的内容（参考下面的“字段说明”）
- [ ] 修改小程序代码`config.js`中的图片文件链接，修改`use_private_tencent_cos`为`true`

注意：图片链接一般组成是`OSS EndPoint`/`文件桶`/`文件路径`，例如`https://cos.ap-nanjing.myqcloud.com/maopu-1258586139/系统/菊花码.jpg`

#### 字段说明
|字段名|类型|说明|举例|
|:----:|:----:|:----:|:----:|
|MP_APPID|string|你的小程序AppID|"XXXXXXXXXXXXXXXX"|
|MP_SECRET|string|你的小程序AppSecret|"YYYYYYYYYYYYYYYYYYYYYYY"|
|LAF_PORT|int|Laf后台端口，默认为443|443|
|LAF_OSS_URL|string|Laf OSS EndPoint，不要有https://前缀，结尾不要有/|"cos.ap-nanjing.myqcloud.com"|
|LAF_BUCKET|string|Laf OSS 文件桶|"maopu-1258586139"|
|OSS_SECRET_ID|string|腾讯云的SecretId|"ABCDEFXXXXXXXXX"|
|OSS_SECRET_KEY|string|腾讯云的SecretKey|"ABCDEFYYYYYYYYYYYYYYYYYY"|

## 测试
- [ ] 重新运行部署指引，保证每一项都是通过
- [ ] 测试上传照片功能是否正常
