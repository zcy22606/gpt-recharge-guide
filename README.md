# 国内 ChatGPT Plus / Pro 充值教程（2026）：支付宝、微信怎么开通 Plus、Pro、Codex、Claude

> **利益相关：** 作者在运营 [OpenMead](https://openmead.com/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide)（AI 会员充值）。下面会把各种开通方式都讲清楚，包括不需要找任何人的办法，你按自己情况选。
>
> **非官方声明：** 本项目与 OpenAI、Anthropic、Google、GitHub 没有任何合作或隶属关系，相关商标归各自所有者。
>
> **安全提示：** 任何情况下都不要把账号密码、邮箱验证码、API Key 交给第三方。

本文更新于 2026-12-12。觉得有用的话点个 ⭐，有新变化会持续更新。

## 最近动态

| 日期 | 变化 | 对订阅和充值的影响 | 来源 |
| --- | --- | --- | --- |
| 2026-12-11 | OpenAI 发布 GPT-6.3 Astra，在 ChatGPT Work 和 Codex 里向 Plus、Pro、Business、Edu、Enterprise 分批推送；Plus、Pro、Business 的 6.3 Astra 用量是 6.2 Astra 的 3 倍，还能分析上传的音频和视频 | 套餐价格不变，同样的额度用 Astra 能干更多活，具体条数官方没公布；Go 和免费版不在名单，想用至少要开 Plus；之前因 Astra 太耗额度想升 Pro 的，先用 6.3 Astra 试一周再决定 | [OpenAI 官方公告](https://openai.com/index/introducing-gpt-6-3-astra/) · [详细解读](https://openmead.com/guides/gpt-6-3-astra/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide) |
| 2026-12-09 | 谷歌开始 30 天试点（到 2027 年 1 月 9 日）：个人 Google AI Ultra 订阅可以在 Amp、fx、Hermes Agent、omp、OpenClaw、OpenCode、Pi 这 7 个编程工具里直接登录用 Gemini 4，另给一份每月额度 | 不占 Antigravity、Gemini 应用和 AI Studio 的额度，额度大小官方没公布；AI Pro、Plus、家庭共享成员、Workspace 都不行，不必只为这个试点升 Ultra；数据可能用于训练，只能连官方名单里的工具，账号池、反代仍违规 | [Google 官方博客](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/) · [详细解读](https://openmead.com/guides/google-ai-ultra-coding-agents-pilot/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide) |
| 2026-12-08 | 谷歌发布图片模型 Nano Banana 3 和 Gemini 出图新界面，18 岁以上 Gemini 用户都能用（免费版也有），额度按订阅区分 | 一次出 10 张图（其他最多 4 张）、在 Pics 和 Docs、Slides、Drive 里用、用订阅登录 AI Studio 只给 Google AI Pro 和 Ultra；各档每天出图数量官方没公布，只为出图升 Ultra 的先在 Pro 上试 | [Google 官方博客](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/) · [详细解读](https://openmead.com/guides/nano-banana-3-gemini-plans/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide) |
| 2026-12-08 | Anthropic：12 月 8 日起 Free、Pro、Max、Ultra 的 Claude 聊天和 Cowork（含桌面版、手机版）不能再选 Claude Sonnet 4.6，推荐换 Sonnet 5.5；Pro、Max、Ultra 的 Claude Code 12 月 17 日起也去掉 | 套餐价格和限额不变，不用为此换套餐；旧对话不删，但部分对话、任务、定时任务不会自动切换，要手动选 Sonnet 5.5，Claude Code 用 `/model` 在 17 日前改；Team、Enterprise 和 API 不受影响 | [Anthropic 帮助中心](https://support.claude.com/en/articles/18537562-claude-sonnet-4-6-is-leaving-the-model-selector-and-model-list) · [详细解读](https://openmead.com/guides/claude-sonnet-4-6-leaves-model-selector/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide) |
| 2026-12-07 | Anthropic 帮助中心：12 月 7 日及以后购买的 Claude usage credits（原「额外用量」）一般 12 个月后过期，一次性、用量包、自动充值都算；之前买的不过期 | 套餐价格和限额不变；靠买额度续用的 Pro、Max、Ultra 用户按需少量买、别囤，关掉自动充值或设每月上限；额度不退款、删号作废。Max、Ultra 每月送的 API 额度是另一回事，每个账单周期就过期 | [Anthropic 帮助中心](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans) · [详细解读](https://openmead.com/guides/claude-usage-credits-expire/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide) |
| 2026-12-05 | 12 月 1 日周额度刷新后，不少 Google AI Ultra 5x、20x 用户反映 Antigravity 里的 Gemini 周额度明显变少（据报道约 40%，谷歌未公开回应）；12 月 5 日 Antigravity 负责人宣布给所有人重置一次 Gemini 额度 | 5 倍、20 倍的官方说法没变，但绝对额度没公布、随时可能调，买 Ultra 按月买、别囤长期；已经是 Ultra 的先用上这次重置，把 AI Credit Overages 设成 Never 防止自动扣 credits | [Varun Mohan 的 X 帖子](https://x.com/_mohansolo/status/2129336314948681895) · [详细解读](https://openmead.com/guides/antigravity-ultra-quota-drop-reset/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide) |
## 一、开通 ChatGPT Plus 的几种方式

| 方式 | 需要准备 | 价格 | 主要问题 |
| --- | --- | --- | --- |
| 官网自己绑卡 | 能扣款的国际信用卡（Visa / Mastercard） | 美区 $20/月，另按账单地址加税 | 很多国内发的卡会被拒；失败多了同一个账号更难过 |
| iOS 应用内订阅 | 对应地区的 Apple ID 和余额 | 按 App Store 所在区定价 | 准备账号和余额步骤多 |
| 低价区官方价代充 | 一个没有订阅的 ChatGPT 账号、一台电脑 | 按菲律宾等地区官方价，Plus 一个月约 ¥115 | 只能给没有任何订阅的账号开 |
| 成品号 | 无 | 最便宜 | 是别人注册的新账号，聊天记录不在，封号一般不保 |
| 共享 / 拼车 | 无 | 便宜 | OpenAI 不允许共享，容易被封，隐私没保障，不建议 |

**怎么选：**

- 有能扣款的国际信用卡：官网自己订阅最省心。
- 有对应地区的 Apple ID 和余额：iOS 订阅。
- 都没有、想用支付宝微信付款：低价区官方价代充，充到你自己的账号。
- 只想短期试用或要副号：成品号，但一定看清质保。

## 二、代充靠不靠谱，看这 5 点

1. **要不要密码。** 正规的只需要在充值页粘贴一次 Session 识别账号，不要密码和验证码。充完可以在 ChatGPT 设置里「退出所有设备」让它失效。
2. **有没有官方订阅邮件和收据。** 充值成功后会收到 OpenAI 的订阅邮件，「设置 → 账单」里能看到订阅和收据。
3. **质保写没写清楚。** 「质保 30 天」「只保开通」「不质保」完全不同。
4. **账号条件写没写清楚。** 卡充一般只能给没有任何订阅的账号开；已经有订阅的要等到期，或者走 iOS 渠道（会覆盖原订阅）。
5. **充失败卡密作不作废。** 好的充值页会先检查账号，不符合条件不扣卡密。

**价格参考：** 美区官网 $20 加上税和卡的手续费，实际 ¥150 上下；低价区官方价一百一二十是正常的。明显低于这个价的，多问一句是不是充到你自己的账号、掉了怎么处理。

详细版：[GPT 代充靠谱吗？先看清这 5 点再下单](https://openmead.com/guides/gpt-topup-safe/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide)

## 三、低价区代充的步骤（以 Plus 为例）

1. 付款后拿到一条**充值链接**，卡密就在链接里。
2. 在**电脑浏览器**打开（先在同一个浏览器登录 ChatGPT），按提示复制 Session 粘贴进去，页面会自动检查账号。
3. 核对账号邮箱后确认，一般 1～2 分钟到账。网页刷新、手机 App 重新打开就能看到订阅。

注意：账号**不能有任何订阅**（没有 Go、Plus、Pro，也没加入 Team）；充值完成前**不要退出** ChatGPT 登录。

## 四、Go、Plus、Pro 怎么选

| 档位 | 适合谁 |
| --- | --- |
| Go | 偶尔查资料、改邮件、翻译，预算最低 |
| Plus | 学生、上班族日常高频使用，大多数人选这个 |
| Pro 100 | Plus 额度经常用完、每天写不少代码 |
| Pro 200 | 每天大量用 Codex 跑项目 |
| Pro 500 | 团队或全天满负荷使用 |

拿不准就先开一个月 Plus。只是 Codex 不够用，可以单独买 Codex 额度，不用升级整个订阅。

详细版：[Go、Plus、Pro 有什么区别](https://openmead.com/guides/chatgpt-go-plus-pro/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide) · [ChatGPT Pro 代充](https://openmead.com/chatgpt-pro/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide) · [Codex 额度不够怎么办](https://openmead.com/guides/codex-quota/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide)

## 五、Claude 和 Gemini

- **Claude Pro**：官方价 $20/月，MAX 5x $100、MAX 20x $200。Claude 风控比 ChatGPT 严，充值对账号要求高（注册时间、KYC、当前没有订阅），也有一定概率不到账。建议先开 Pro。详见 [Claude Pro 和 MAX 怎么选](https://openmead.com/guides/claude-pro-max/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide)。
- **Gemini**：活动代开最便宜但随时可能掉；个人稳定使用选正规充值的 Pro；要 Ultra 的看清质保，大多只保首次登录。详见 [Gemini Pro 和 Ultra 怎么选](https://openmead.com/guides/gemini-pro-ultra/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide)。地区报错、反重力（Antigravity）登录和额度问题，单独整理在 [Gemini 和 Antigravity 国内使用指南](https://github.com/zcy22606/gemini-antigravity-guide)。

## 常见问题

**低价区开的 Plus 和美区有区别吗？**
订阅、额度、功能都一样，只是按哪个国家的官方价付款，账单上可能显示当地货币。和你的账号在哪注册、人在哪都没有关系。

**已经有订阅还能代充吗？**
卡充要等现在的订阅到期；不想等可以走 iOS 渠道，会覆盖原订阅，剩余天数不累加。详见 [已有订阅还能代充吗](https://openmead.com/guides/chatgpt-topup-existing-plan/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide)。

**掉订阅了怎么办？**
先在「设置 → 账单」确认是不是真的掉了，再看买的是哪种质保。掉订阅和封号不是一回事，封号基本都不在质保范围。详见 [ChatGPT 掉订阅了怎么办](https://openmead.com/guides/chatgpt-subscription-dropped/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide)。

## 不想折腾的话

作者在做的 [OpenMead](https://openmead.com/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide)：低价区官方价充到你自己的账号，支付宝、微信、银联、USDT 付款，每个版本的地区、质保、适用账号都写在商品页上。

---

ChatGPT 需要在 OpenAI 支持的国家和地区使用，请遵守所在地法律法规和各平台服务条款。欢迎提 Issue 补充或纠错。
