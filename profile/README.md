# 古诗词背诵 · 多端项目

帮助小学生按艾宾浩斯记忆曲线背诵古诗词。同一个 Rust 后端 + MySQL，服务 iOS、H5/PWA、微信小程序三个客户端；三端复习算法（间隔表）保持一致。

## 仓库

| 仓库 | 端 | 技术栈 | 说明 |
|---|---|---|---|
| [chinese-poetry-ios](https://github.com/chinese-poetry-app/chinese-poetry-ios) | iOS App | SwiftUI + SwiftData | 本地优先，配置服务器后支持登录与云同步 |
| [chinese-poetry-h5](https://github.com/chinese-poetry-app/chinese-poetry-h5) | H5 / PWA | Vue 3 + TS + Vite + Vant | 可添加到手机桌面，全屏体验 |
| [chinese-poetry-mp](https://github.com/chinese-poetry-app/chinese-poetry-mp) | 微信小程序 | 原生 WXML/WXSS/JS | 支持微信 openid 绑定与一键登录 |
| [chinese-poetry-backend](https://github.com/chinese-poetry-app/chinese-poetry-backend) | 服务端 + 管理后台 | Rust / Axum 0.7 + SQLx + MySQL；Vue 3 | JSON API + SPA 管理后台 |

## 共用约定

- **认证**：JWT 双令牌（access + refresh）自动续期；Argon2 密码哈希；微信登录由服务端用 AppSecret 换 openid，AppSecret 不下发客户端。
- **复习算法**：`INTERVALS` 间隔表（mastered / reviewing / learning / new）在三端逐行一致，改一处必须同步另外两处；下次复习日期由客户端计算后上传，后端只做存储。
- **诗库**：后端为唯一权威数据源（8 万+ 首），iOS 与小程序登录后拉取并缓存，本地数据作离线兜底。
- **拼音**：iOS 用 CFStringTransform + 多音字修正表，H5 用 pinyin-pro，小程序用构建期预生成数据；三端多音字修正表同源。

## 生产环境

- 服务地址：`https://poetry.xiuyuan.xin`
- 部署：本机 `make docker-push` → 服务器 `cd /root/compose/poetry && make`
- 管理后台：同域 SPA
