# Wish and Dev

> 本 Wiki 只是公开的阅读导航，当前产品范围以 [mykcs/product-selection 的 README](https://github.com/mykcs/product-selection/blob/main/README.md) 和对应页面源码为准。旧 Apple Watch 专题的网址是兼容入口，不再是主仓库名。

**仓库定位：** 静态「选购商品」网站，分别维护 Osprey 背包、Apple Watch、iPhone 与 Mac 的比较/选择页面。

## Wish：我们想帮助访客做什么？

- [当前 Wish 文件](https://github.com/mykcs/product-selection/blob/main/docs/wish/LATEST.md) 记录 Osprey 背包、Apple Watch、iPhone 与 Mac 的选购目标；当前产品范围和页面清单以 [README](https://github.com/mykcs/product-selection/blob/main/README.md) 为准。
- 不应将历史或静态价格当作实时行情；配置、地区、税费、汇率以及购买资格要标明来源和日期。
- [Osprey 系列价格证据及维护规则](https://github.com/mykcs/product-selection/blob/main/docs/decisions/2026-10-14-osprey-series-us-prices.md) 属于当前对应品类事实，不要把价格手抄到本 Wiki。

## Dev：怎么维护？

- [当前 Dev](https://github.com/mykcs/product-selection/blob/main/docs/dev/LATEST.md) · [AGENTS.md](https://github.com/mykcs/product-selection/blob/main/AGENTS.md) · [Agent 文档路由](https://github.com/mykcs/product-selection/blob/main/docs/agents/README.md)
- [站点入口](https://mykcs-product-selection.vercel.app) · [源代码仓库](https://github.com/mykcs/product-selection)
- 修改不同商品页面时保持独立；按实际变更验证链接和价格逻辑。GitHub CI 通过不等于 Vercel Production 更新。

## 维护原则

产品目标、价格证据、路由源码以及 Vercel 实际部署各有不同权威来源。本 Wiki 提供导航，不复制可随日期变化的事实。改 Wish/Dev 所属文件后再同步 Wiki，避免旧项目名称再次出现。
