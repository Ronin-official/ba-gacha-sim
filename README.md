# Blue Archive Gacha Sim ／ 蔚蓝档案三服抽卡模拟器

单文件网页模拟器。卡池按 **日服历史档期 + 进度差模型** 推算，覆盖国服 / 国际服 / 日服。

> 页面本身为中文界面。非中文用户可直接使用浏览器的自动翻译（Chrome / Edge 右键 → 翻译成 English）。

## 数据范围与来源

```
历史档期   日服 2021/2/4 开服 ～ 2026/10/7 最新卡池
           共 199 个招募档期 ／ 512 条 PickUp 卡池（同期并行的多池已合并）
未来档期   国服 / 国际服档期由「进度差模型」推算
           国际服历史档期来自 enead API 实测
           国服含手工校准的官方档期，均非官方排期
立绘来源   基沃托斯古书馆 kivo.wiki
兜底立绘   SchaleDB
学生名册   SchaleDB
```

## 运行方式

```
强制联网     进站前会做远端连通性握手，离线 / 断网直接拦截
数据不落盘   卡池与立绘在运行时从 CDN 拉取
存档         只存在本机浏览器（localStorage），不上传
```

## 声明

```
本页面与官方无关，仅供娱乐与学习交流。
游戏内容、角色与立绘版权归 NEXON / Yostar 所有。
仓库内不含立绘原图，运行时仅引用第三方公开源。
代码部分：MIT。
```

## 部署到 GitHub Pages

```
① 新建 public 仓库
② 把 index.html 放根目录
③ Settings → Pages → Deploy from a branch
   Branch: main ／ 目录: /
④ 等 1–2 分钟，访问 https://<用户名>.github.io/<仓库名>/
⑤ 以后 push 即自动更新
```

---

# English

A single-file web simulator for Blue Archive gacha banners, covering **JP / CN / Global** servers.
Banner dates are derived from the JP history plus a **server progress-offset model**.

> The UI is in Chinese. Non-Chinese readers can just use the browser's built-in translation
> (Chrome / Edge: right click → Translate to English). No separate localization is shipped.

## Data range and sources

```
Historical banners   JP server, 2021/02/04 launch through 2026/10/07
                     199 banner periods / 512 PickUp banners
                     (parallel banners merged; you can still pick which one to pull)
Future banners       CN / Global dates are estimated by the progress-offset model
                     Global history is measured against the enead API
                     CN includes manually calibrated official dates
                     None of the estimated dates are official schedules
Artwork              Kivotos Library  kivo.wiki
Fallback artwork     SchaleDB
Student names        SchaleDB
```

## How it runs

```
Online required   a connectivity handshake runs before the app opens;
                  offline / blocked networks are stopped at the gate
Nothing bundled   banner data and artwork are fetched from CDNs at runtime
Save data         browser localStorage only; nothing is uploaded
```

## Disclaimer

```
Unofficial fan project, for entertainment and study only.
Game content, characters and artwork belong to NEXON / Yostar.
This repository ships no artwork files; third-party public sources are
referenced at runtime.
Code: MIT.
```

## Deploy to GitHub Pages

```
1. Create a public repository
2. Put index.html in the repository root
3. Settings → Pages → Deploy from a branch
   Branch: main  /  folder: /
4. Wait 1-2 minutes, open https://<user>.github.io/<repo>/
5. Every push updates the site automatically
```
