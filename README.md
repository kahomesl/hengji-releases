<p align="center">
  <a href="https://kahomesl.github.io/hengji-releases/"><img src="docs/cover.png" width="100%" alt="衡记 · Android 个人账本。收支、存款与投资，放在同一本账里。"></a>
</p>

<p align="center">
  <a href="https://kahomesl.github.io/hengji-releases/"><strong>产品主页 ↗</strong></a>　 · 　<a href="https://github.com/kahomesl/hengji-releases/releases/latest"><strong>下载 Android 版 ↓</strong></a>　 · 　<a href="#安装与升级">安装与升级</a>　 · 　<a href="https://github.com/kahomesl/hengji-releases/releases">历史版本</a>
</p>

## 日常记账

**衡记** 把收支、账户余额和投资盈亏分开记录。打开总览，先看这个月结余多少，再从明细里找出钱花在了哪里。记一笔时可以直接选择分类、付款账户和日期。

<p align="center">
  <a href="docs/screens/overview.png"><img src="docs/screens/overview.png" alt="衡记 · 总览，查看净资产走势与月度预算" width="30%"></a>&nbsp;&nbsp;
  <a href="docs/screens/details.png"><img src="docs/screens/details.png" alt="衡记 · 明细，按月份、账户、分类或金额筛选" width="30%"></a>&nbsp;&nbsp;
  <a href="docs/screens/entry.png"><img src="docs/screens/entry.png" alt="衡记 · 记一笔，输入餐饮支出 38.50 元" width="30%"></a>
</p>
<p align="center"><strong>总览　 · 　明细　 · 　记一笔</strong></p>

## 资产与投资

同一家银行可以按开户地区分别管理，每个账户下都能记录多种货币和多笔存单。境外银行的投资账户可共用同币种活期或独立记录资金。同一只股票可合并查看，点开能逐户核对持仓和交易。投资页按市场查看股票、基金、ETF 和数字货币现货，区分港股通的人民币结算、港股直投的港币结算和美股的美元结算。

<p align="center">
  <a href="docs/screens/assets.png"><img src="docs/screens/assets.png" alt="衡记 · 资产，查看资产分布与各账户余额" width="35%"></a>　　　
  <a href="docs/screens/invest.png"><img src="docs/screens/invest.png" alt="衡记 · 投资，查看持仓市值与盈亏" width="35%"></a>
</p>
<p align="center"><strong>资产　 · 　投资</strong></p>

<p align="center"><sub>以上截图来自衡记 1.8 内置示例账本，金额和持仓均为虚构。<a href="https://kahomesl.github.io/hengji-releases/#gallery">放大浏览全部界面 ↗</a></sub></p>

## 一笔钱，只算一次

- **存定期**　从活期转存时扣减本金，补录已有存单不会再次扣款。支取时只有实收利息计入收入。
- **跨币转账**　转出 100 美元、另付 2 美元手续费，账户共扣 102 美元。转入账户记实际到账金额，只有手续费计入支出。
- **支付通知**　同一笔消费可能同时收到银行和支付平台的通知。疑似重复的记录会留在本机，等你核对再入账。

## 安装与升级

支持 **Android 9 及以上** 的 64 位设备（arm64-v8a、x86_64），面向 Android 17。全部功能免费，无需注册，无广告。

1. 打开[最新正式版](https://github.com/kahomesl/hengji-releases/releases/latest)，在 **Assets** 下选择以 `.apk` 结尾的安装包。
2. 首次安装后，可在 **账本设置 → 浏览示例账本** 试记。退出后，示例改动不会写入个人账本。
3. 从 1.9.3 起，进入 **账本设置 → 版本更新 → 检查更新**，点 **下载新版**。在应用内完成下载和校验后，点 **安装新版**，按 Android 提示确认更新。1.9.2 及更早版本请先从[正式发布页](https://github.com/kahomesl/hengji-releases/releases/latest)下载 APK 覆盖安装。

> [!IMPORTANT]
> 升级前建议在 **账本设置 → 导出加密备份** 保存一份副本，妥善保管密码。请直接覆盖安装。**不要卸载旧版或清除应用数据**，否则可能丢失本地账本。

## 应用锁

在 **账本设置 → 应用锁** 设置独立密码后，可选择指纹或九宫格图案解锁。离开应用会自动锁定。指纹由 Android 验证，部分机型也允许其他强生物识别。应用密码无法在线找回，请妥善保管加密备份和备份密码。

## 数据与联网

日常记账可以离线使用。账本在设备上加密保存，换机时需要自行导出和恢复。截图识别在本机完成，通知识别需要主动授权。衡记不要求填写网银、券商或交易所密码。

<details>
<summary><strong>前台刷新与每日行情会发送什么？</strong></summary>

投资页默认在前台每 15 秒尝试查询股价，每 60 秒尝试查询港元和美元参考汇率，可随时关闭。每日行情默认关闭。开启后，应用按市场查询公开报价和参考汇率，证券或基金代码会发往相应行情服务。报价可能延迟，买卖、分红和实际结算金额需自行登记。账本按北京时间记日，以人民币汇总，估值更新不会改写历史收支。
</details>

<details>
<summary><strong>自动检查更新会安装新版本吗？</strong></summary>

自动检查默认关闭。开启后，应用回到前台时每 24 小时最多自动检查一次。检查只查询 GitHub 正式版信息，不发送账本内容。下载和安装都由你确认。
</details>

---

<sub>此仓库仅提供产品介绍、示例截图及正式版本。请下载 Releases 中的签名 APK。GitHub 自动生成的 Source code 压缩包不包含应用源码。机构名称和标志仅用于辨认账户，不代表合作或背书。</sub>
