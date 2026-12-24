# Shadowrocket 去广告模块

小火箭从 URL 安装，开 HTTPS 解密信任证书；广告还在就卸载重装 App。

| 模块 | 作用 | 链接 |
| --- | --- | --- |
| 🚀 APP去广告ultra | 全 App 开屏广告 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/adultra.sgmodule` |
| 🚀 APP去广告ultra+ | 全 App 广告融合版 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/adultraplus.sgmodule` |
| 🎵 汽水音乐 | 去广告 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/qishui.sgmodule` |
| 🎧 酷狗音乐 | 去广告 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/kugou.sgmodule` |
| 🎧 酷狗概念版 | 去广告 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/kugou-concept.sgmodule` |
| ▶️ YouTube / Music | 去广告+画中画+后台 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/youtube.sgmodule` |

## Stash 覆写

Stash 覆写 → 从 URL 安装，开 HTTPS 解密信任证书。

| 模块 | 作用 | 链接 |
| --- | --- | --- |
| 🎵 汽水音乐 | 去广告 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/qishui.stoverride` |

## 简介与注意事项

### 🚀 APP去广告ultra
简介：融合版轻量档（1176 行），专打各 App 启动开屏和弹窗广告。
注意：MITM 名单较大、脚本远程加载；和 ultra+ 二选一，别叠开。

### 🚀 APP去广告ultra+
简介：融合版全量档（5301 行），2675 条广告域名拦截 + 2112 条重写 + 435 条脚本，覆盖最全。
注意：MITM 含银行/支付类域名，脚本远程加载，介意隐私慎开；规则多耗电、误杀概率高，App 异常先关它（配置 → 模块 → 右上角 ··· 勾选禁用）；和单 App 模块重叠，别全叠开。

### 🎵 汽水音乐
简介：去开屏、弹窗、播放器推广，精简首页和我的页面。
注意：装完广告还在，把汽水音乐卸载重新下载一次再打开。Stash 版用 qishui.stoverride，覆写 → 从 URL 安装。

### 🎧 酷狗音乐 / 酷狗概念版
简介：去开屏、弹窗、横幅、评论区和播放器广告；概念版另精简乐库和搜索页。
注意：用哪个版本装哪个，别两个都开。

### ▶️ YouTube / YouTube Music
简介：一个模块管两个 App，去视频和信息流广告，带画中画、后台播放。
注意：YouTube 流量需走代理才生效；画中画/后台可在 App 设置里关。

## 通用注意

- 都需要开 HTTPS 解密（MITM）并信任小火箭证书，否则不生效。
- 关模块：配置 → 模块 → 右上角 ··· 勾选禁用（没有开关）。

来源：汽水/酷狗 [iKeLee](https://github.com/QingRex/LoonKissSurge)，YouTube [Maasea](https://github.com/Maasea/sgmodule)，ultra/ultra+ [yfamilys](https://yfamilys.com)，版权归原作者。
