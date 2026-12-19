# 特斯拉 Fleet API 免费接入笔记

不用买第三方订阅，官方接口免费（每月 $10 免费额度，个人轻度使用够）。

## 步骤
1. developer.tesla.cn 注册个人开发者应用，先给特斯拉账号开多因素认证。
2. 权限勾：车辆信息、车辆位置、车辆命令、车辆充电管理。
3. 生成 EC prime256v1 密钥对，公钥放到自己域名的
   `/.well-known/appspecific/com.tesla.3p.public-key.pem`
   （没有域名可用 GitHub Pages 免费子域名，仓库根目录放 `.nojekyll`）。
4. Allowed Origin 填 `https://你的域名/`（末尾斜杠不能少），
   Redirect URI 填同域下的回调页。
5. Partner 注册 + OAuth 授权拿到 token。
6. 打开 `https://tesla.com/_ak/你的域名` 配对虚拟钥匙。
7. 车辆命令必须走签名协议（Vehicle Command Protocol），
   可用官方开源 teslamotors/vehicle-command 构建 tesla-control。

## 注意
- 私钥和 client secret 绝不进仓库。
- 查状态会唤醒车辆；车休眠时别轮询。
- 官方不提供历史行程、电池健康度、车内湿度。
