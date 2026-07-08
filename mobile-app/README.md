# HBuilderX 手机 App 壳

这个目录是独立的 uni-app Vue 3 工程，用全屏 `web-view` 加载部署后的 Next.js
新前端。业务代码、接口和数据库仍然运行在服务器上，App 不内置服务端程序。

## 打包前准备

1. 将 Next.js 前端和 NestJS 后端部署到服务器，并确保手机能访问。
2. 为站点配置有效的 HTTPS 证书。
3. 修改 `config.js`，把 `APP_WEB_URL` 换成正式登录地址，例如：

   ```js
   export const APP_WEB_URL = 'https://app.example.com/login';
   ```

4. 用 HBuilderX 打开本目录，不要打开仓库根目录。

当前联调地址已经配置为 `http://39.98.72.26:3303/login`，可用于 Android
内部测试。该地址没有 HTTPS，不应直接作为应用商店正式版本的服务器地址。

## Android 调试与打包

1. 在 HBuilderX 中选择“运行 → 运行到手机或模拟器 → 运行到 Android App 基座”。
2. 真机验证登录、页面跳转、上传图片、下载文件和安卓返回键。
3. 在 `manifest.json` 的可视化界面填写 DCloud AppID、应用图标和启动图。
4. 选择“发行 → 原生 App-云打包”。
5. 选择 Android，填写应用包名和自己的签名证书，生成 APK 或 AAB。

正式发布时必须保存好 Android 签名文件、别名和密码。以后升级必须继续使用同一份签名。

## iOS 打包

iOS 需要 Apple Developer 账号、Bundle ID、发布证书和描述文件。配置完成后，在
“发行 → 原生 App-云打包”中选择 iOS。提交 App Store 前还需准备隐私政策、权限用途
说明和审核账号。

## 注意事项

- `localhost` 和 `127.0.0.1` 在手机中指向手机自身，不能用于正式 App。
- 当前 HTTP 地址只用于 Android 内部联调。账号和密码会经过未加密网络传输，
  iOS 网络安全策略与应用商店审核也可能拒绝此配置，正式发布必须升级为 HTTPS。
- App 加载的是线上页面，因此服务器停机时 App 也不可用；页面更新通常无需重新发包。
- 当前壳面向普通统一登录入口。若要让 `owner` 使用 App，应单独确认现有端口隔离策略，
  不要直接把 owner 专属入口混入普通 App。
- 图标建议准备一张无圆角、1024×1024 的 PNG 原图，再由 HBuilderX 自动生成各尺寸。
