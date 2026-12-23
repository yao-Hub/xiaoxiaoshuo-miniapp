# 西瓜啃书小程序上下文

## 项目定位

- 对外品牌：西瓜啃书。
- 历史名称：小小小说、西瓜伴读。
- 技术栈：uni-app、Vue 3、TypeScript、Vite。
- 本地目录：`D:\project\xiaoxiaoshuo-miniapp`。
- GitHub：`https://github.com/yao-Hub/xiaoxiaoshuo-miniapp`。
- 当前版本以 `package.json` 为准；提交微信平台的版本和构建号以实际发布记录为准。

## 账号和权限

- 只使用微信登录，首次登录自动创建独立微信身份。
- 新微信用户默认试用规则由后台配置，当前产品逻辑为阅读和听书分别开具试用或永久权限。
- 用户和内容权限归属于微信身份，不提供账号密码登录或账号绑定。
- 本地搜索历史、阅读历史与当前微信身份的服务端历史按记录合并。
- 微信用户可在“我的”页面修改昵称和头像。
- 小程序用户和管理员是两套独立身份，管理员不能直接登录小程序。

## 搜索与阅读

- 支持书名搜索和网址访问。
- 启动时无登录态自动微信登录；点击搜索时仍无登录态也先登录，再继续搜索。
- 搜索与目录要求登录；正文要求有效阅读权限。
- 目录、上一章、下一章、返回、搜索历史和阅读历史均需可用；历史支持删除单条和清空。
- 阅读滚动使用 uni-app `scroll-view` 和微信 `ScrollViewContext`：
  - https://uniapp.dcloud.net.cn/component/scroll-view.html
  - https://developers.weixin.qq.com/miniprogram/dev/api/ui/scroll/ScrollViewContext.html
- 听书与睡眠定时说明见 `docs/audiobook-sleep-timer.md`。
- 当前页转整章听书说明见 `docs/from-current-page-audiobook.md`。

## 微信审核

- 无权限时只显示“内容暂不可用”，不显示申请权限、等待管理员开通或权限到期提示。
- 第一版不主动提示申请权限，不自动跳转到登录页。
- 功能不可用时使用中性文案。
- 备案和介绍材料不承诺或强调未开放的阅读能力。
- 微信服务器域名白名单使用 `https://xiaoxiaoshuo.top` 等域名，不使用用户 IP。
- 不按普通用户 IP 建立访问白名单。

## 开发与验证

```powershell
npm run lint
npm run format:check
npm run type-check
npm test
npm run build:mp-weixin
```

- 微信开发者工具导入 `dist/build/mp-weixin` 或开发构建目录。
- 阅读位置、滚动、历史合并、搜索和主题逻辑已有专项测试，修改后必须全部通过。
- 微信开发者工具上传和提审无法由脚本自动完成。
- 只有用户明确要求时才推送 GitHub、上传体验版或提交审核。
