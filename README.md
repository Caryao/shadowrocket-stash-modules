# 去广告模块

小火箭和 Stash 的去广告模块，装前开 HTTPS 解密信任证书，广告还在就卸载重装 App。

## 小火箭

配置 → 模块 → + → 从 URL 安装

| 模块 | 链接 |
| --- | --- |
| APP去广告ultra | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/adultra.sgmodule` |
| APP去广告ultra+ | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/adultraplus.sgmodule` |
| 汽水音乐 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/qishui.sgmodule` |
| 酷狗音乐 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/kugou.sgmodule` |
| 酷狗概念版 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/kugou-concept.sgmodule` |
| YouTube / Music | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/youtube.sgmodule` |

## Stash

覆写 → + → 从 URL 安装

| 模块 | 链接 |
| --- | --- |
| 汽水音乐 | `https://raw.githubusercontent.com/Caryao/shadowrocket-modules/main/qishui.stoverride` |

## 说明

- **ultra / ultra+**：全 App 开屏弹窗广告，ultra 轻量、ultra+ 全量，二选一别叠开。ultra+ 的 MITM 含银行支付域名，介意隐私慎开。
- **汽水音乐**：去开屏、弹窗、播放器推广，精简首页。广告还在就卸载重装汽水。
- **酷狗 / 概念版**：去开屏、弹窗、横幅广告。用哪个装哪个。
- **YouTube**：去广告带画中画后台，流量走代理才生效。
- 关模块：小火箭 配置 → 模块 → ··· 勾选禁用；Stash 覆写列表左滑禁用。

来源：[iKeLee](https://github.com/QingRex/LoonKissSurge)、[Maasea](https://github.com/Maasea/sgmodule)、[yfamilys](https://yfamilys.com)，版权归原作者。
