# 国内 ChatGPT Plus / Pro 充值教程（2026）：支付宝、微信怎么开通 Plus、Pro、Codex、Claude

> **利益相关：** 作者在运营 [OpenMead](https://openmead.com/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide)（AI 会员充值）。下面会把各种开通方式都讲清楚，包括不需要找任何人的办法，你按自己情况选。
>
> **非官方声明：** 本项目与 OpenAI、Anthropic、Google、GitHub 没有任何合作或隶属关系，相关商标归各自所有者。
>
> **安全提示：** 任何情况下都不要把账号密码、邮箱验证码、API Key 交给第三方。

本文更新于 2026-12-31。觉得有用的话点个 ⭐，有新变化会持续更新。

## 最近动态

| 日期 | 变化 | 对订阅和充值的影响 | 来源 |
| --- | --- | --- | --- |
| 2026-12-29 | Anthropic 在帮助中心正式说明：Claude 桌面版的防欺诈测试 12 月 15 日到 27 日在不到 10% 的 Free、Pro、Max、Ultra 账号上运行，Team、Enterprise、API 不在内；iOS、Android App 也有类似测试；都已关闭，收集的数据正在删除 | 测试起因是账号滥用激增，据 CNBC 报道主要是转卖给被封用户和不支持地区的账号，共享号、转售号风险不会降低；收集项里包括是否用 VPN 或代理、国家；自己的账号规则没变，桌面版更新到 20.3155.2 以上、手机 App 更新到最新；数据是否用于封号官方没说 | [Anthropic 帮助中心](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) · [详细解读](https://openmead.com/guides/claude-fraud-prevention-test-official-notice/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide) |
| 2026-12-27 | Anthropic：据报道，Claude 桌面版（Windows、macOS）里藏了一个设备检测模块 Umber Finch，会查硬件标识、网络和代理设置、有没有虚拟机或自动化工具；Anthropic 员工 Addy Osmani 在 X 上说，这是在部分桌面账号上做的测试，用来抓批量养号和转售 Claude 访问的人，不读聊天，已经关闭；12 月 28 日的 20.3155.2 版已删掉 | 共享号、拼车、转售的 Claude 访问正是这次要抓的对象，本来就违反条款，以后被封的风险更高；自己注册、自己付费、只自己用的账号规则没变，桌面版更新到最新；查了哪些数据、发回了什么，Anthropic 没发正式公告 | [XDA 报道](https://www.xda-developers.com/people-are-accusing-claude-of-spying-on-their-computers-as-anthropic-removes-test-code-to-catch-resellers/) · [详细解读](https://openmead.com/guides/claude-desktop-umber-finch-device-check/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide) |
| 2026-12-25 | OpenAI：据 Codex 负责人 Tibo 在 X 上的帖子，12 月 25、26 日（太平洋时间）连续两天给 Codex 全员重置额度，额度直接回到 100%，并说 27 日还有一次；同时帮助中心写明付费的即时重置暂停购买 | 手里有重置卡、离到期还远的先别用，刚用完又赶上全员重置卡不退；到期前 48 小时内额度低于 100% 就能用卡；谁能拿到、是否连带刷新 ChatGPT 共用额度官方没公布；现在买不到即时重置，额度常不够的只能等重置、买 credits、买 Codex 额度或升级 Pro | [OpenAI 帮助中心](https://help.openai.com/en/articles/20001498-how-resets-work-in-codex) · [详细解读](https://openmead.com/guides/codex-christmas-resets-instant-reset-paused/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide) |
| 2026-12-23 | OpenAI：ChatGPT 和 Codex 上线声音生成，用文字生成并叠加音效、环境声、纯音乐和旁白，所有付费套餐（从 Go 起）在网页和桌面可用，免费版和 API 没有；ChatGPT 里要用 Work 并开高推理 | 不能做带歌词的歌、演唱、模仿艺人风格、克隆声音，也不能上传音频来改；会占 ChatGPT 和 Codex 共享额度，每段扣多少官方没公布；想让声音按画面卡点要配 GPT-6.3 Astra，得 Plus 及以上，Go 的 Work 有限 | [OpenAI 帮助中心](https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex) · [详细解读](https://openmead.com/guides/chatgpt-codex-sound-generation/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide) |
| 2026-12-21 | Anthropic 发布 Claude Opus 5.6 和 Sonnet 5.6，所有付费套餐都能用，免费版默认模型改成 Sonnet 5.6；Pro、Max、Ultra、Team 的 Claude Code 默认模型换成 Opus 5.6（要 v2.1.354 以上），Enterprise 仍默认 Opus 5.5；API 价格不变，Opus 5.5、Sonnet 5.5 还在 | 套餐价格和 5 小时、每周限额没公布变化，不用为新模型换档，Pro 就能用 Opus 5.6 和 Claude Code；Sonnet 5.6 在 Claude Code 默认设置下大约多耗 10%，可调低强度；敏感请求会自动转到旧模型；想留在旧版用 `/model claude-opus-5-5` | [Anthropic 官方公告](https://www.anthropic.com/news/claude-opus-5-6-and-sonnet-5-6) · [详细解读](https://openmead.com/guides/claude-opus-5-6-sonnet-5-6/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide) |
| 2026-12-21 | Anthropic：Claude 节日用量活动，12 月 21 日到 2027 年 1 月 3 日（太平洋时间）Pro、Max、Ultra、Team 在 Claude 和 Claude Code 里的用量只按一半计入 5 小时和每周限额，不用报名，App Store、Google Play 订阅也算；12 月 21 日前开始的套餐另送一次额度重置 | 同样的额度能多用一倍，重度用 Claude Code 的可以把大任务排在这两周；额度重置要在 12 月 24 日 23:59（太平洋时间）前到「设置 → 用量」手动用，降级后不能用；Pro 用 Fable 仍扣 usage credits、不打折；免费版、API、usage credits 不在活动里 | [Anthropic 帮助中心](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion) · [详细解读](https://openmead.com/guides/claude-holiday-2x-usage/?utm_source=github&utm_medium=readme&utm_campaign=recharge-guide) |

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
