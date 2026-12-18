# DESIGN.md — Whatnot Fee Calculator（2026-12-18 改版）

气质：「直播竞拍舞台」。黑紫底、荧光粉=佣金/青=到手、SOLD 牌+直播红点、Anton 大字标题。
防撞：与 tiktok 浅灰紫取景框、ebay 冷灰白账行、hyrox 沥青黑荧光柠檬全不同。

## Token
- --bg:#150a24 --panel:#1f1038 --pink:#ff2e88 --cyan:#22e6ee --muted:#b9a8d9
- 字体：Anton 标题 / Barlow 正文，数字 tabular
- 骨架：全宽 1180px 横向竞拍轨道（结果道→类目道→档位道→售价道→阶梯道→对比道）；手机吸底结果条
- 视觉图（随输入动）：七档佣金阶梯（随类目变高低、选中粉阶可点）+ 类目对比条（随档位动）+ 官方表选中格高亮
- 交互：类目/档位 chip 点选、四周销售额自动定档、反推目标到手价、结果可分享（URL 参数）
- 文案 693 词；护标题/canonical(fawn)/GA4 G-8NX2ETDVLX/结构化（WebApplication+FAQPage）/七档费率表
- 真实图片资产 v2（2026-12-19 资产重判）：撤 hero 右侧图卡。assets/live-auction.webp（1200x675/约79KB）改深色舞台背景全幅铺底（100vw、brightness .72 + 黑紫渐变压暗，上42%→下95%），标题与竞拍轨道计算卡作前景浮在舞台上（半透明面板+粉边辉光）。竞拍的资产是氛围，不是插图。顺修顶栏 padding 被 .wrap 特异性覆盖的旧 bug。盲评82。
