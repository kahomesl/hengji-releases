<p align="center">
  <a href="https://kahomesl.github.io/hengji-releases/"><img src="docs/cover.png" width="100%" alt="衡记 2.0，Android 个人账本。浅色总览与深色投资页面。"></a>
</p>
<p align="center">
  <a href="https://github.com/kahomesl/hengji-releases/releases/download/v2.1.0/Hengji-2.1.0.apk"><strong>下载 APK ↓</strong></a>　 · 　<a href="https://kahomesl.github.io/hengji-releases/"><strong>产品主页 ↗</strong></a>　 · 　<a href="https://kahomesl.github.io/hengji-releases/#tour">新版功能</a>
</p>

**衡记 2.1** 是一款免费、无广告的 Android 个人账本，把日常开销、银行存款和投资放在同一本账里。你可以从一笔退款查回原单，从年度结余看到当月收支，也能把券商交割单上的扣款与原先的估算逐笔核对。

<p align="center"><sub>截图来自 2.0.0 正式版，基于内置示例数据补录虚构交易，金额和报价仅供演示。点击图片可看原图。</sub></p>

## 2.1 新增了什么？

- **一笔付款，多份凭证。** 银行通知、支付截图和导入记录可关联到同一笔流水。疑似重复项保留给你核对。
- **接着上次对账。** 保留逐笔勾选，修改已核对的转账前可以先看两边的影响。
- **提前看未来 30 天的余额。** 周期账单、定投和信用卡还款按账户与币种分别预测，已关联的本期账单不会重复预扣。
- **少填几次。** 常用交易可存为模板，商户规则能先试跑。小屏记账时，金额和数字键盘保持可见。

[查看 2.1.0 更新说明](https://github.com/kahomesl/hengji-releases/releases/tag/v2.1.0)

## 退了 68 元，实际花了多少？

超市结账 **268 元**，一笔扣款分成居家 168 元、购物 100 元。第二天退回 68 元，原单上能看到已退金额和剩余可退的 **200 元**。退款在到账当月冲减支出，分类预算也会按原单比例回补。分次报销同样能追溯到原单。

<p align="center">
  <a href="docs/screens/split.png"><img src="docs/screens/split.png" alt="衡记 2.0 · 拆分支出" width="30%"></a>&nbsp;&nbsp;
  <a href="docs/screens/refund.png"><img src="docs/screens/refund.png" alt="衡记 2.0 · 原单退款" width="30%"></a>&nbsp;&nbsp;
  <a href="docs/screens/details.png"><img src="docs/screens/details.png" alt="衡记 2.0 · 明细" width="30%"></a>
</p>
<p align="center"><sub>拆分支出　 · 　原单退款　 · 　明细</sub></p>

[在主页逐步查看这笔消费 →](https://kahomesl.github.io/hengji-releases/#refund)

## 房租到期，确认后入账

房租、订阅、工资可以按周、月、季或年设置。到期时可以确认实付金额、跳过本期或暂停计划。每月的总预算和分类额度可单独设置。打开年度报告，点某个月就能查看当月收支。

<p align="center">
  <a href="docs/screens/plans.png"><img src="docs/screens/plans.png" alt="衡记 2.0 · 周期账单与报销" width="30%"></a>&nbsp;&nbsp;
  <a href="docs/screens/budget.png"><img src="docs/screens/budget.png" alt="衡记 2.0 · 分类预算" width="30%"></a>&nbsp;&nbsp;
  <a href="docs/screens/annual.png"><img src="docs/screens/annual.png" alt="衡记 2.0 · 年度报告" width="30%"></a>
</p>
<p align="center"><sub>周期账单与报销　 · 　分类预算　 · 　年度报告</sub></p>

## 活期、定期与持仓

同一家银行可以按开户地区分开管理。一个账户里能放多种货币、多笔存单和投资资金。存定期可以从活期转入，也可直接补录已有存单。**2.0 支持部分提前支取和到期续存**，本金在账户间转移，实收利息才计入收入。

<p align="center">
  <a href="docs/screens/assets.png"><img src="docs/screens/assets.png" alt="衡记 2.0 · 资产" width="30%"></a>&nbsp;&nbsp;
  <a href="docs/screens/deposits.png"><img src="docs/screens/deposits.png" alt="衡记 2.0 · 定期存单" width="30%"></a>&nbsp;&nbsp;
  <a href="docs/screens/reconcile.png"><img src="docs/screens/reconcile.png" alt="衡记 2.0 · 余额对账" width="30%"></a>
</p>
<p align="center"><sub>资产　 · 　定期存单　 · 　余额对账</sub></p>

**余额对不上时**，先选对账日，再填银行的日终余额。示例里两边相差 32.60 元，可以逐笔勾选已核实的流水，差额归零后再确认。核对过程不会自动改写余额。[查看余额对账和逐笔勾选 →](https://kahomesl.github.io/hengji-releases/#accounts)

## 在支付宝买基金，银行卡扣款怎么记？

持有的基金可以归在支付宝，实际从银行卡或余额宝扣款。打开「投资 → 基金定投」，按名称、简拼或六位代码查找人民币场外基金，核对 A、C 等份额类别。每期先登记实际扣款，等确认单再补录份额、申购费和确认日。待确认款和持仓只计一次。

衡记负责本机提醒和记账，不登录支付宝或代扣。净值采用天天基金已公布的数据，可能延迟。

## 港股通实扣多少人民币？

示例里买入 100 股，每股 350 港元。先按汇率和税费估算扣款 **¥29,778.00**。交割单到手后，输入含税费的实付净额 **¥29,836.50**，确认后替换原估算，账户只多扣 **¥58.50**。

<p align="center">
  <a href="docs/screens/invest.png"><img src="docs/screens/invest.png" alt="衡记 2.0 · 投资" width="30%"></a>&nbsp;&nbsp;
  <a href="docs/screens/performance.png"><img src="docs/screens/performance.png" alt="衡记 2.0 · 待交割与期间收益" width="30%"></a>&nbsp;&nbsp;
  <a href="docs/screens/settle.png"><img src="docs/screens/settle.png" alt="衡记 2.0 · 港股通交割核对" width="30%"></a>
</p>
<p align="center"><sub>投资　 · 　待交割与期间收益　 · 　港股通交割核对</sub></p>

同一只股票可合并查看，再按券商核对持仓和成本。港股通与港股直投保留各自的结算币种。投资页还可按市场和账户筛选、查看期间收益，在原币成本明确时区分股价与汇率对盈亏的影响。[看港股通核对步骤 →](https://kahomesl.github.io/hengji-releases/#investing)

## 浅色与深色外观

总览看本月结余和净资产走势。在明细中按月份、分类、账户和金额查找流水。点中间的加号记录一笔收支或转账，跨币种转账可以单独写手续费。打开「显示与提醒」，可切换浅色、深色或跟随系统。

<p align="center">
  <a href="docs/screens/overview.png"><img src="docs/screens/overview.png" alt="衡记 2.0 · 总览" width="30%"></a>&nbsp;&nbsp;
  <a href="docs/screens/entry.png"><img src="docs/screens/entry.png" alt="衡记 2.0 · 记一笔" width="30%"></a>&nbsp;&nbsp;
  <a href="docs/screens/nightinvest.png"><img src="docs/screens/nightinvest.png" alt="衡记 2.0 · 深色投资" width="30%"></a>
</p>
<p align="center"><sub>总览　 · 　记一笔　 · 　深色投资</sub></p>

<details>
<summary><strong>展开查看深色总览、明细、记一笔和资产</strong></summary>

<p align="center">
  <a href="docs/screens/night.png"><img src="docs/screens/night.png" alt="衡记 2.0 · 深色总览" width="43%"></a>&nbsp;&nbsp;
  <a href="docs/screens/nightdetails.png"><img src="docs/screens/nightdetails.png" alt="衡记 2.0 · 深色明细" width="43%"></a>
</p>
<p align="center"><sub>深色总览　 · 　深色明细</sub></p>

<p align="center">
  <a href="docs/screens/nightentry.png"><img src="docs/screens/nightentry.png" alt="衡记 2.0 · 深色记一笔" width="43%"></a>&nbsp;&nbsp;
  <a href="docs/screens/nightassets.png"><img src="docs/screens/nightassets.png" alt="衡记 2.0 · 深色资产" width="43%"></a>
</p>
<p align="center"><sub>深色记一笔　 · 　深色资产</sub></p>

</details>

[在产品主页切换全部五页的浅色和深色外观 →](https://kahomesl.github.io/hengji-releases/#gallery)

## 误删、恢复和换机

以下操作在个人账本中使用，试用时请先退出示例模式。

- **删错一笔**　流水回收站保留最近 100 笔删除记录，恢复时会检查关联账户和交易。
- **恢复整本账**　可在重要改动前手动创建恢复点。开启每日自动保留后，每天首次修改前保存一份，最多 7 份。点开可先核对笔数，确认后才覆盖。
- **换手机**　本机恢复点会随卸载一起丢失。请另行导出加密备份，妥善保存文件和密码。

<p align="center">
  <a href="docs/screens/recover.png"><img src="docs/screens/recover.png" alt="衡记 2.0 · 本机恢复点" width="30%"></a>&nbsp;&nbsp;
  <a href="docs/screens/restore.png"><img src="docs/screens/restore.png" alt="衡记 2.0 · 恢复预览" width="30%"></a>&nbsp;&nbsp;
  <a href="docs/screens/backup.png"><img src="docs/screens/backup.png" alt="衡记 2.0 · 加密备份" width="30%"></a>
</p>
<p align="center"><sub>本机恢复点　 · 　恢复预览　 · 　加密备份</sub></p>

### 2.0 还有这些变化

- 导入人民币 CSV 时按资金账户预览。疑似重复的行默认不勾选，银行与支付平台的重复通知也会留待核对。
- 信用卡支持分期和还款提醒，贷款还款时可以分开记录本金和利息。可选的到期通知隐藏名称与金额。
- 投资记录支持拆送股、红利再投、USDT 计价、币币兑换和跨交易所划转。

[查看 2.1.0 版本说明](https://github.com/kahomesl/hengji-releases/releases/tag/v2.1.0)　·　[历史版本](https://github.com/kahomesl/hengji-releases/releases)

## 安装与升级

已安装 2.1.0 预览版的用户，请手动下载正式包覆盖安装一次，无需卸载。

支持 **Android 9 及以上** 的 64 位设备（arm64-v8a、x86_64），面向 Android 17。全部功能免费，无需注册，无广告。

1. [下载安装包](https://github.com/kahomesl/hengji-releases/releases/download/v2.1.0/Hengji-2.1.0.apk)，按系统提示完成安装。也可在[最新正式版](https://github.com/kahomesl/hengji-releases/releases/latest)的 **Assets** 下选择 APK。
2. 首次安装后，可在 **账本设置 → 浏览示例账本** 试记。退出后，示例改动不会写入个人账本。
3. 从 1.9.3 起，进入 **账本设置 → 版本更新 → 检查更新**，点 **下载新版**。在应用内完成下载和校验后，点 **安装新版**，按 Android 提示确认更新。1.9.2 及更早版本请先从[正式发布页](https://github.com/kahomesl/hengji-releases/releases/latest)下载 APK 覆盖安装。

> [!IMPORTANT]
> 升级前建议在 **账本设置 → 导出加密备份** 保存一份副本，妥善保管密码。请直接覆盖安装。**不要卸载旧版或清除应用数据**，否则可能丢失本地账本。

## 应用锁与桌面小组件

在 **账本设置 → 应用锁** 设置独立密码后，可选择指纹或九宫格图案解锁。离开应用会自动锁定。指纹由 Android 验证，部分机型也允许其他强生物识别。应用密码无法在线找回，请妥善保管加密备份和备份密码。

桌面可添加 2×1、4×1、2×2 和 4×2 等尺寸的小组件。可在账本设置里控制金额显示。开启应用锁后，桌面仅保留快捷入口。

## 数据与联网

日常记账可以离线使用。账本在设备上加密保存，换机时需要自行导出和恢复。截图识别在本机完成，通知识别需要主动授权。衡记不要求填写网银、券商或交易所密码。

<details>
<summary><strong>前台刷新与每日行情会发送什么？</strong></summary>

投资页默认在前台每 15 秒尝试查询股价，每 60 秒尝试查询港元和美元参考汇率，可随时关闭。每日行情默认关闭。开启后，应用按市场查询公开报价和参考汇率，联网搜索时会发送搜索词，查询报价时会发送相应证券或基金代码。报价可能延迟，买卖、分红和实际结算金额需自行登记。账本按北京时间记日，以人民币汇总，估值更新不会改写历史收支。
</details>

<details>
<summary><strong>自动检查更新会安装新版本吗？</strong></summary>

自动检查默认关闭。开启后，应用回到前台时每 24 小时最多自动检查一次。检查只查询 GitHub 正式版信息，不发送账本内容。下载和安装都由你确认。
</details>

---

<sub>此仓库仅提供产品介绍、示例截图及正式版本。请下载 Releases 中的签名 APK。GitHub 自动生成的 Source code 压缩包不包含应用源码。机构名称和标志仅用于辨认账户，不代表合作或背书。</sub>
