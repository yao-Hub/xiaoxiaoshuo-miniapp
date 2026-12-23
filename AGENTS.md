# 西瓜啃书微信小程序开发规范

开始开发前读取：

1. [通用 Agent 规则](https://github.com/yao-Hub/codex-standards/blob/main/AGENTS.md)
2. [编码原则](https://github.com/yao-Hub/codex-standards/blob/main/docs/CODING_PRINCIPLES.md)
3. [前端原则](https://github.com/yao-Hub/codex-standards/blob/main/docs/FRONTEND_PRINCIPLES.md)
4. [提交与发布原则](https://github.com/yao-Hub/codex-standards/blob/main/docs/DELIVERY_PRINCIPLES.md)
5. [小程序项目上下文](https://github.com/yao-Hub/xiaoxiaoshuo-miniapp/blob/main/docs/PROJECT_CONTEXT.md)

本文件只记录微信小程序专属规范；与通用原则冲突时以本文件为准。

## 项目范围

- 仓库：[yao-Hub/xiaoxiaoshuo-miniapp](https://github.com/yao-Hub/xiaoxiaoshuo-miniapp)
- 技术栈：uni-app、Vue 3、TypeScript、Vite
- 对外品牌：西瓜啃书；内部包名和兼容标识保留 `xiaoxiaoshuo`。
- AppID、版本和构建号以 `package.json`、manifest 与微信公众平台实际提交为准。

## 工程结构

- 请求统一使用 `src/services/http.ts`，不在页面直接调用 `uni.request`。
- 书籍搜索结果卡片位于 `src/components/book/BookResultCard.vue`。
- 阅读、听书、历史和登录逻辑按页面与 Service 分层，避免巨型页面。
- TTS 和阅读位置相关行为参考 `docs/` 中现有设计文档。

## 账号与权限

- 必须使用微信登录，用户和内容权限归属于微信身份。
- 不提供账号密码登录或已有账号绑定。
- 登录、内容权限、到期时间和服务端历史合并由后端最终校验。
- 阅读与听书权限是独立能力；后台禁用只影响单个微信用户。
- 本地搜索历史和阅读历史要与当前微信身份的服务端历史按记录合并。
- 微信审核版本无权限时使用中性文案“内容暂不可用”，不提示申请权限、管理员开通或权限到期。

## 页面与交互

- 支持书名搜索、网址访问、目录、阅读、上一章、下一章、返回和历史管理。
- 支持听书、连续播放和睡眠定时；具体行为以 `docs/` 和现有测试为准。
- 应用启动或搜索时如无登录态，先自动微信登录，成功后继续用户动作。
- 返回操作必须中断不再需要的请求和语音播放。
- 目录、正文、空数据、失败和无权限状态要明确区分。
- 滚动方案遵循：
  - [uni-app scroll-view](https://uniapp.dcloud.net.cn/component/scroll-view.html)
  - [微信 ScrollViewContext](https://developers.weixin.qq.com/miniprogram/dev/api/ui/scroll/ScrollViewContext.html)

## 微信审核与安全

- 第一版不主动提示申请权限，不自动跳转登录页。
- 备案和介绍材料使用中性产品描述，不承诺未开放能力。
- 微信服务器域名白名单只保存域名，不保存普通用户 IP。
- 普通用户访问控制依靠登录身份、数据库权限和到期时间，不建立用户 IP 白名单。
- `.env`、开发日志、微信密钥和构建缓存不提交 Git。

## 验证命令

```powershell
npm run lint
npm run format:check
npm run type-check
npm test
npm run build:mp-weixin
```

- 修改滚动、位置恢复、历史合并、听书或权限提示时补充相应 Vitest 测试。
- 只有用户明确要求时才上传 GitHub、提交微信审核或发布生产版本。
