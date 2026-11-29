<div align="center">

# apifm-ttapi

### api工厂 · 抖音 / 字节小程序 SDK

**开放的 SaaS 开发平台 —— 你只管写前端，后台、接口、服务器，全部开箱即用。**

[![npm version](https://img.shields.io/npm/v/apifm-ttapi?style=for-the-badge&logo=npm&color=CB3837)](https://www.npmjs.com/package/apifm-ttapi)
[![npm downloads](https://img.shields.io/npm/dm/apifm-ttapi?style=for-the-badge&logo=npm&color=blue)](https://www.npmjs.com/package/apifm-ttapi)
[![license](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)](LICENSE)
[![platform](https://img.shields.io/badge/平台-抖音小程序-000000?style=for-the-badge&logo=tiktok)](https://www.it120.cc/)

[🌐 官网](https://www.it120.cc/) ·
[📖 SDK 文档](https://www.it120.cc/) ·
[🧪 在线调试](https://api.it120.cc/doc.html) ·
[🧩 开源项目大全](https://www.it120.cc/help/uq920k.html) ·
[💬 加入交流群](#-交流与支持)

</div>

---

## 🚀 官网入口

> ### 👉 完整教程、后台管理、在线调试、AI 一键开发，请访问官网：**[https://www.it120.cc/](https://www.it120.cc/)**
>
> 登录后台即可获得专属域名（subDomain）与商户 ID，免费会员可直接体验。

---

## ✨ 项目简介

**api工厂** 提供现成的 SaaS 管理后台，并开放**全部前后台接口与 SDK**。你专注写前端，小程序、App、H5、网站一套数据全搞定：

- 🧱 **无需写接口**：商品、订单、用户、内容、支付、营销等常用业务模块已就绪
- 🖥️ **无需买服务器**：后端由 api工厂 驱动，克隆代码即可运行
- 🔓 **接口全开放**：不用我们的后台，也能自建后台，或把管理功能集成进 ERP 等现有系统
- 🤖 **AI 友好**：配置 MCP 后，AI 自动检索 SDK 方法并生成调用代码
- ⚡ **实时生效**：后台修改商品、Banner、内容，应用端立即同步，发布无需改代码

**`apifm-ttapi`** 是 api工厂 面向 **抖音 / 字节小程序** 的官方 SDK。

## 🌍 全平台 SDK

| 平台 | npm / 依赖 | 仓库 |
| :--- | :--- | :--- |
| 微信小程序 | `apifm-wxapi` | [GitHub](https://github.com/gooking/apifm-wxapi) · [码云](https://gitee.com/javazj/apifm-wxapi) |
| **抖音小程序（本项目）** | `apifm-ttapi` | [GitHub](https://github.com/gooking/apifm-ttapi) |
| Vue / H5 / Web | `apifm-webapi` | [GitHub](https://github.com/gooking/apifm-webapi) |
| uni-app | `apifm-uniapp` | 见[官网](https://www.it120.cc/) |
| Flutter | `apifm`（pub） | [GitHub](https://github.com/gooking/apifm-flutter) |
| 纯 HTML | `apifm.min.js` | 无需 npm、无需打包 |

> 同时覆盖：微信小程序 / 支付宝小程序 / 抖音小程序 / QQ 小程序 / H5·Web / uni-app / Flutter / Android·iOS / 鸿蒙 HarmonyOS

---

## ⚡ 快速开始

### 第 0 步：获取专属域名和商户 ID

下面所有示例中的 `你的subDomain` 和 `你的商户ID`，都在后台查看：

1. 登录 [管理后台](https://www.it120.cc/)
2. 左侧菜单点击 **工厂设置 → 商户信息**
3. 复制 **专属域名** 与 **商户ID**

> 💡 专属域名默认为 32 位，可以自行修改成更短、好记的域名；修改后代码里也要同步替换。

### 第 1 步：确认环境

抖音小程序 npm 能力要求：**基础库不低于 2.12.0**，**开发者工具 3.1.1 及以上**。

### 第 2 步：增加 npm 支持

项目根目录需存在 `package.json`，没有的话先执行：

```bash
npm init
```

### 第 3 步：安装并构建 npm

```bash
npm install apifm-ttapi
```

安装后在抖音开发者工具中执行 **构建 npm**，提示成功后才能使用。

### 第 4 步：初始化并调用

`init()` 与 `setMerchantId()` 在 `app.js` 中全局执行一次即可，之后任意页面都能调用 SDK 方法读写后台数据：

```javascript
// app.js
const WXAPI = require('apifm-ttapi')
WXAPI.init('你的subDomain')
WXAPI.setMerchantId(你的商户ID)

// 任意页面
const res = await WXAPI.banners()
if (res.code == 0) {
  this.setData({ banners: res.data })
}
```

上面的例子读取了后台发布的 Banner 轮播图，后台发布，小程序端这样简单调用即可。

### 返回值说明

所有方法返回 `Promise`，数据结构统一为 `{ code, msg, data }`：

| 字段 | 说明 |
| :--- | :--- |
| `code` | 错误码，`0` 表示成功，其他数字均表示错误 |
| `msg` | `code` 不为 0 时，返回具体的错误说明 |
| `data` | `code` 为 0 时返回的业务数据 |

---

## 🧭 其他平台使用方法

<details>
<summary><b>微信小程序 · apifm-wxapi</b></summary>

```bash
npm init               # 无 package.json 时执行
npm install apifm-wxapi
```

在微信开发者工具点击「工具 → 构建 npm」，然后：

```javascript
// app.js
const WXAPI = require('apifm-wxapi')
WXAPI.init('你的subDomain')
WXAPI.setMerchantId(你的商户ID)

// 任意页面
const res = await WXAPI.banners()
if (res.code == 0) {
  this.setData({ banners: res.data })
}
```

开源参考：[wechat-app-mall](https://github.com/EastWorld/wechat-app-mall) · [码云镜像](https://gitee.com/javazj/wechat-app-mall)

</details>

<details>
<summary><b>Vue / H5 · apifm-webapi</b></summary>

```bash
npm install apifm-webapi
```

```javascript
// main.js
import WEBAPI from 'apifm-webapi'
WEBAPI.init('你的subDomain')
WEBAPI.setMerchantId(你的商户ID)
Vue.prototype.$wxapi = WEBAPI

// 方式一：组件内直接调用
const res = await this.$wxapi.banners()
if (res.code == 0) {
  this.banners = res.data
}

// 方式二：按需引入（已全局初始化，无需再次 init）
const WXAPI = require('apifm-webapi')
const res2 = await WXAPI.banners()
```

开源参考：[vueMinishop](https://github.com/gooking/vueMinishop) · [码云镜像](https://gitee.com/javazj/vueMinishop)

</details>

<details>
<summary><b>uni-app · apifm-uniapp</b></summary>

```bash
npm install apifm-uniapp
```

```javascript
// main.js
import WXAPI from 'apifm-uniapp'
WXAPI.init('你的subDomain')
WXAPI.setMerchantId(你的商户ID)
Vue.prototype.$wxapi = WXAPI

// 方式一：无需引入
const res = await this.$wxapi.banners()
if (res.code == 0) {
  this.banners = res.data
}

// 方式二：按需引入（已全局初始化，无需再次 init）
const WXAPI2 = require('apifm-uniapp')
const res2 = await WXAPI2.banners()
```

</details>

<details>
<summary><b>Flutter · apifm</b></summary>

```yaml
# pubspec.yaml
dependencies:
  apifm: ^0.0.5
```

```bash
flutter pub get
```

```dart
import 'package:apifm/apifm.dart' as WXAPI;

WXAPI.init('你的subDomain');
WXAPI.setMerchantId(你的商户ID);
final res = await WXAPI.banners();
```

示例项目：[apifm-flutter-demo](https://github.com/gooking/apifm-flutter-demo)

</details>

<details>
<summary><b>纯 HTML · apifm.min.js</b></summary>

无需 npm、无需打包，每个页面只引入一次：

```html
<script src="https://www.apifm.com/apifm.min.js"></script>
<script>
  APIFM.init('你的subDomain')
  APIFM.setMerchantId(你的商户ID)

  // 写法一：then
  APIFM.banners().then(res => {
    if (res.code == 0) console.log(res.data)
    else console.error(res.msg)
  })

  // 写法二：async / await
  // const res = await APIFM.banners()
</script>
```

常见问题：`APIFM is not defined` 说明 script 路径不对，或代码写在了引入之前；不要用 `file://` 直接打开页面，建议使用本地服务器；跨域报错请在后台确认域名访问设置。

</details>

---

## 🤖 AI 一键开发（MCP）

在 AI 开发工具里添加一段 MCP 配置，AI 会自动检索合适的 SDK 方法并完成调用，你只需要说出需求，例如「开发一个 3 级商品分类页面」。

支持 Cursor、Claude、Trae、Qoder、Windsurf、Codex、Kiro、Copilot。

```json
{
  "mcpServers": {
    "api工厂": {
      "type": "http",
      "url": "https://common.apifm.com/你的subDomain/mcp/endpoint",
      "autoRecall": true
    }
  }
}
```

## 🏆 为什么选择 api工厂

| 维度 | 传统 SaaS 产品 | api工厂 |
| :--- | :--- | :--- |
| 产品形态 | 完整封装的系统，只能在既定功能内操作 | 灵活的开发平台，可二次开发与深度定制 |
| 自由度 | 受限于固定界面与功能模块 | 通过 SDK 快速集成功能，界面与交互完全自己定义 |
| 目标用户 | 普通用户、企业管理者 | 开发者与技术团队 |
| 接口开放度 | 通常仅开放有限接口 | 开放全部前台、后台接口 |

---

## 🧩 开源项目大全

以下项目后端全部由 [api工厂](https://www.it120.cc/) 驱动，**无需自建服务器，克隆代码即可运行**。完整清单见：[api工厂开源项目大全](https://www.it120.cc/help/uq920k.html)。

### 快速选型

| 你的需求 | 推荐项目 |
| :--- | :--- |
| 照片浏览 / 交易（AI 人脸识别找照片） | 光影集市 |
| 盲盒交友社交小程序 | 盲盒交友（uni-app） |
| 生成 SEO 友好的纯静态官网 | 静筑 Apistatic（CLI 工具） |
| 微信小程序商城 | wechat-app-mall、天使童装、fire-shop-lite |
| 餐饮扫码点餐 | bee、面馆风格点餐 |
| 跨端商城（一套代码多端发布） | 天使童装 uni-app 版、简约商城 |
| Flutter 原生 App | apifm-flutter-demo、仿瑞幸咖啡、FireShop |
| H5 商城 | vueMinishop、v-shop |
| 企业官网 / 个人展示 | qiyeweizan、WX、moments |
| 行业场景（健身 / 棋牌室 / 酒店 / 烘焙 / 回收 / 饭卡） | 见下方行业场景 |

### 🔥 一、最新重点项目

| 项目 | 简介 | 链接 |
| :--- | :--- | :--- |
| **光影集市**<br>照片浏览与交易小程序 | 摄影师上传作品，用户通过浏览或 **AI 人脸识别**精准找到相关照片，加入购物车后用账户余额支付，购买后可下载原图到相册 | [GitHub](https://github.com/gooking/photo-trading) · [码云](https://gitee.com/javazj/photo-trading) · [GitCode](https://gitcode.com/gooking2/photo-trading) |
| **盲盒交友**（uni-app）<br>盲盒玩法 + 匿名社交 | 用户把自己的信息投放到「盲盒」，其他用户消耗解锁次数后随机解锁，产生双向匿名交友体验 | [GitHub](https://github.com/gooking/blindBoxDating) · [码云](https://gitee.com/javazj/blindBoxDating) · [GitCode](https://gitcode.com/gooking2/blindBoxDating) |
| **静筑 Apistatic**<br>一键生成纯静态站点的 CLI | 对接 api工厂开放 API，一键生成整套纯静态 HTML 站点，可部署至 GitHub Pages、OSS、CDN，天然 SEO 友好。支持全量/增量构建、自定义 Nunjucks 主题模板、文章图片自动本地化 | [GitHub](https://github.com/gooking/apistatic) · [码云](https://gitee.com/javazj/apistatic) · [GitCode](https://gitcode.com/gooking2/apistatic) |

### 💬 二、微信小程序

**商城类**

| 项目 | 链接 |
| :--- | :--- |
| wechat-app-mall（微信商城小程序） | [GitHub](https://github.com/EastWorld/wechat-app-mall) · [码云](https://gitee.com/javazj/wechat-app-mall) · [GitCode](https://gitcode.com/gooking2/wechat-app-mall) |
| TianguoguoXiaopu（天使童装商城） | [原版](https://github.com/walcer/TianguoguoXiaopu) · [升级改进版](https://github.com/gooking/TianguoguoXiaopu) |
| fire-shop-lite（轻量商城） | [GitHub](https://github.com/thundersword/fire-shop-lite) |
| orange-housekeeper-applet（橙子管家） | [码云](https://gitee.com/lanyanys/orange-housekeeper-applet) |

**餐饮点餐类**

| 项目 | 链接 |
| :--- | :--- |
| bee（扫码点餐） | [GitHub](https://github.com/woniudiancang/bee) · [码云](https://gitee.com/woniudiancang/bee) · [GitCode](https://gitcode.com/gooking2/bee) |
| 面馆风格点餐小程序 | [码云](https://gitee.com/javazj/noodle_shop_procedures) |
| 点餐 Demo 演示（wechat-app-order） | [GitHub](https://github.com/EastWorld/wechat-app-order) |

**名片分享**

| 项目 | 链接 |
| :--- | :--- |
| visitingCard（名片分享小程序） | [GitHub](https://github.com/gooking/visitingCard) · [码云](https://gitee.com/javazj/visitingCard) · [GitCode](https://gitcode.com/gooking2/visitingCard) |

**企业 / 个人展示**

| 项目 | 链接 |
| :--- | :--- |
| WX | [GitHub](https://github.com/wangwenzhiwwz/WX) |
| qiyeweizan（企业微站） | [GitHub](https://github.com/gooking/qiyeweizan) · [码云](https://gitee.com/javazj/qiyeweizan) |
| moments | [GitHub](https://github.com/gooking/moments) · [码云](https://gitee.com/javazj/moments) |

**行业场景**

| 项目 | 链接 |
| :--- | :--- |
| 健身房小程序（Fitness_wxApp） | [GitHub](https://github.com/Mocha-L/Fitness_wxApp) |
| 无人棋牌室 | [GitHub](https://github.com/gooking/wurenqipai) · [码云](https://gitee.com/javazj/wurenqipai) |
| 酒店客房服务小程序 | [GitHub](https://github.com/gooking/hotelRoomService) · [码云](https://gitee.com/javazj/hotelRoomService) |
| 面包店风格小程序 | [GitHub](https://github.com/gooking/bread) · [码云](https://gitee.com/javazj/bread) |

### 📱 三、uni-app 跨端项目

| 项目 | 链接 |
| :--- | :--- |
| 天使童装 uni-app 版（uni-app-mall） | [GitHub](https://github.com/gooking/uni-app-mall) · [码云](https://gitee.com/javazj/uni-app-mall) |
| 简约商城（uni-app--mini-mall） | [GitHub](https://github.com/gooking/uni-app--mini-mall) · [码云](https://gitee.com/javazj/uni-app--mini-mall) |
| 仿海底捞订座排队（dingzuopaidui） | [GitHub](https://github.com/gooking/dingzuopaidui) · [码云](https://gitee.com/javazj/dingzuopaidui) |
| 旧物回收 / 废品回收（recycle） | [GitHub](https://github.com/gooking/recycle) · [码云](https://gitee.com/javazj/recycle) |
| 会员卡（饭卡）储值消费系统（mealcard） | [GitHub](https://github.com/gooking/mealcard) · [码云](https://gitee.com/javazj/mealcard) · [GitCode](https://gitcode.com/gooking2/mealcard) |

> 盲盒交友也是 uni-app 项目，见「最新重点项目」。

### 🌐 四、H5 项目

| 项目 | 链接 |
| :--- | :--- |
| vueMinishop（Vue H5 商城） | [GitHub](https://github.com/gooking/vueMinishop) · [码云](https://gitee.com/javazj/vueMinishop) |
| v-shop（Vue 商城） | [GitHub](https://github.com/JoeshuTT/v-shop) · [码云](https://gitee.com/joeshu/v-shop) |

### 🦋 五、Flutter App 项目

| 项目 | 链接 |
| :--- | :--- |
| apifm-flutter-demo（api工厂 Flutter 示例） | [GitHub](https://github.com/gooking/apifm-flutter-demo) |
| 仿瑞幸咖啡 App（flutter_luckin_coffee） | [GitHub](https://github.com/meetqy/flutter_luckin_coffee) · [码云](https://gitee.com/meetqy/flutter_luckin_coffee) |
| FireShop（Flutter 商城） | [GitHub](https://github.com/z251257144/FireShop) |

### 🎵 六、其他平台小程序

| 项目 | 链接 |
| :--- | :--- |
| 头条 / 抖音小程序商城（tt-app-mall） | [GitHub](https://github.com/EastWorld/tt-app-mall) |
| 小红书小程序·企业微站（xhs-qiyeweizan） | [GitHub](https://github.com/gooking/xhs-qiyeweizan) · [码云](https://gitee.com/javazj/xhs-qiyeweizan) |

> 📢 如果你也有接口使用 api工厂 的优秀开源前端项目，欢迎告诉我们，收录进清单。

---

## 💬 交流与支持

<div align="center">

| 💼 企业微信交流群 | ➕ 添加微信好友 |
| :---: | :---: |
| <img src="https://cdn.nlark.com/yuque/0/2021/png/572726/1638925657534-e0374638-ae10-42cd-b35c-4dba633728b1.png" width="220px" alt="企业微信交流群"> | <img src="https://cdn.nlark.com/yuque/0/2026/png/572726/1768359743269-63d05d92-d809-4b18-8465-6fa0dbc438f4.png" width="220px" alt="添加微信好友"> |
| 扫码加入企业微信群，与开发者一起交流 | 扫码添加好友，获取技术支持 |

</div>

## 📚 相关资源

- 🌐 [api工厂官网](https://www.it120.cc/)
- 🧪 [api 接口文档 / 在线调试](https://api.it120.cc/doc.html)
- 📖 [5 分钟使用教程](https://www.yuque.com/apifm/doc/mdldsd)
- 📦 [Demo 程序下载](https://github.com/gooking/apifm-wxapi-demo)
- 📝 [功能说明文档](instructions.md)
- 🪞 镜像仓库：[GitHub](https://github.com/gooking/apifm-ttapi)

## 📄 授权协议

[MIT License](LICENSE) © gooking

<div align="center">

**如果这个项目对你有帮助，欢迎 ⭐ Star 支持！**

### 👉 [立即访问官网 https://www.it120.cc/](https://www.it120.cc/) 👈

</div>
