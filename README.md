# Shadowrocket / Stash 去广告模块

小火箭和 Stash 的去广告模块，装前开 HTTPS 解密信任证书，广告还在就卸载重装 App。没跳过广告就退掉 App 后台，重新点一次。

## 小火箭

配置 → 模块 → + → 从 URL 安装

| 模块 | 链接 |
| --- | --- |
| APP去广告ultra | `https://raw.githubusercontent.com/Caryao/shadowrocket-stash-modules/main/adultra.sgmodule` |
| APP去广告ultra+ | `https://raw.githubusercontent.com/Caryao/shadowrocket-stash-modules/main/adultraplus.sgmodule` |
| 汽水音乐 | `https://raw.githubusercontent.com/Caryao/shadowrocket-stash-modules/main/qishui.sgmodule` |
| 酷狗音乐 | `https://raw.githubusercontent.com/Caryao/shadowrocket-stash-modules/main/kugou.sgmodule` |
| 酷狗概念版 | `https://raw.githubusercontent.com/Caryao/shadowrocket-stash-modules/main/kugou-concept.sgmodule` |
| YouTube / Music | `https://raw.githubusercontent.com/Caryao/shadowrocket-stash-modules/main/youtube.sgmodule` |

## Stash

覆写 → + → 从 URL 安装

| 模块 | 链接 |
| --- | --- |
| 汽水音乐 | `https://raw.githubusercontent.com/Caryao/shadowrocket-stash-modules/main/qishui.stoverride` |
| YouTube / Music | `https://raw.githubusercontent.com/Caryao/shadowrocket-stash-modules/main/youtube.stoverride` |

## 说明

<details>
<summary>APP去广告 ultra / ultra+</summary>

全 App 开屏弹窗广告，ultra 轻量（1176 行）、ultra+ 全量（5301 行），二选一别叠开。

ultra+ 的 MITM 含银行支付域名，脚本远程加载，介意隐私慎开；规则多耗电，App 异常先关它。
</details>

<details>
<summary>汽水音乐</summary>

去开屏、弹窗、播放器推广和歌曲页视频推广，精简首页和我的页面。

广告还在就卸载重装汽水。
</details>

<details>
<summary>酷狗音乐 / 酷狗概念版</summary>

去开屏、弹窗、横幅、评论区和播放器广告；概念版另精简乐库和搜索页。

用哪个版本装哪个，别两个都开。
</details>

<details>
<summary>YouTube / YouTube Music</summary>

一个模块管两个 App，去视频和信息流广告，带后台播放和画中画悬浮窗。

需开启 MitM over HTTP/2 和 QUIC 回退保护，流量走代理才生效。
</details>

<details>
<summary>通用注意</summary>

- 需要开 HTTPS 解密（MITM）并信任证书，否则不生效。
- 关模块：小火箭 配置 → 模块 → ··· 勾选禁用；Stash 覆写列表左滑禁用。
</details>

作者：[iKeLee](https://github.com/QingRex/LoonKissSurge)、[Maasea](https://github.com/Maasea/sgmodule)、[yfamilys](https://yfamilys.com)、Caryao
