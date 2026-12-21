# Codex 额度用完了怎么办？额度怎么算、多久重置、怎么查、怎么买（2026 年 12 月）

> 最后核对：2026-12-21，依据 OpenAI 帮助中心原文。[返回总指南](README.md)
>
> 利益声明：作者经营第三方充值店铺 [AI Buff](https://aibuff.app/?utm_source=github&utm_medium=guide&utm_content=codex_top)。

**一句话回答：** Codex 额度用完后有四个办法：等重置、用账号里的免费重置、买额度（credits）、升级套餐。Plus 同时有 5 小时和每周两个限制，Pro 只有每周限制。剩余额度和重置时间在 ChatGPT 的“设置 > 用量”里看，命令行里输入 `/status` 也能看。

快速跳转：[额度怎么算](#codex-额度是怎么算的) · [各套餐限制](#各套餐的限制周期) · [怎么查](#怎么查剩余额度和重置时间) · [用完了怎么办](#用完了怎么办) · [任务做到一半用完](#任务做到一半额度用完会怎样) · [重置规则](#重置是怎么回事) · [常见问题](#常见问题)

## Codex 额度是怎么算的？

- **ChatGPT 和 Codex 共用一份额度。** 从 2026 年 12 月起，Plus、Pro 和 Business 的用量在 ChatGPT 和 Codex 之间共享。
- **按 token 计量。** 推理等级越高、模型越高级、任务越复杂，消耗越多。
- **百分比不对应固定次数。** 用量页显示的剩余百分比，换算不成固定的消息条数或任务数。
- **Instant 模式聊天不占额度。** 但高推理、语音和图片生成会计入。

来源：[《Understanding ChatGPT and Codex shared usage limits》](https://help.openai.com/en/articles/20001625-understanding-chatgpt-and-codex-shared-usage-limits)。

## 各套餐的限制周期

| 套餐 | 限制周期 | 说明 |
|---|---|---|
| Plus | 5 小时 + 每周 | 两个周期都要有剩余才能用。5 小时重置不会补每周额度 |
| Pro 100 / 200 / 500 | 每周 | 只有每周限制，档位越高额度越多 |
| Go | 每月 | 用量较少；Codex 云端任务不包括 Go |
| Free | 有限 | Codex 云端任务不包括 Free |

Plus 常见的情况：每周额度还剩不少，但 5 小时额度用完了，一样会被限制，要等 5 小时窗口重置。

来源：同上，以及[《Using Codex with your ChatGPT plan》](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)、[《How resets work in Codex》](https://help.openai.com/en/articles/20001498-how-resets-work-in-codex)。

## 怎么查剩余额度和重置时间？

- **ChatGPT 网页或应用：** 设置 > 用量（Settings > Usage）。
- **Codex 桌面应用：** 设置 > 用量与账单（Usage & billing）。
- **Codex 命令行：** 会话中输入 `/status`。
- 如果限制提示里写了某个模型或功能的重置时间，以提示里的为准。

## 用完了怎么办？

| 办法 | 适合谁 | 说明 |
|---|---|---|
| 等重置 | 不着急 | Plus 等 5 小时或每周重置，Pro 等每周重置 |
| 用免费重置 | 账号里有可用重置 | 见下文[重置是怎么回事](#重置是怎么回事) |
| 买额度（credits） | 偶尔超出 | Plus、Pro 可以不换套餐直接加购。先扣套餐自带用量，用完才扣额度 |
| 升级套餐 | 经常不够用 | Plus 经常不够就升 Pro。Pro 没有 5 小时限制 |
| 换 Instant 聊天 | 只是想聊天 | 不占额度，但不会继续正在跑的 Codex 任务 |

额度在哪里买：Plus、Pro 用户在“设置 > 用量”里购买。Free 和 Go 用户目前只有小部分人能买，买了也不会提高套餐自带的上限。

## 任务做到一半，额度用完会怎样？

如果在一轮任务进行中碰到限制，Codex 可以把这一轮做完（在合理使用范围内）。之后要继续，就得加购额度、使用重置、升级，或者等重置。

## 重置是怎么回事？

除了按周期自动刷新，OpenAI 有时会发放一次性的免费重置：

- **存入账户的重置（banked reset）：** 不会马上刷新，你自己选时间用，要在到期前用掉。在桌面应用的“用量与账单”里使用，命令行里输入 `/usage` 选择兑换。至少一项额度剩余低于 80% 才能用；到期前最后 48 小时，任一额度低于 100% 就能用。
- **自动重置：** 直接作用在活动覆盖的账号上，不用兑换。
- 两种重置都是促销福利，不保证会有，也不会永久提高套餐额度。
- 重置可能改变下次刷新的时间，但不改变订阅的扣费日期。
- **OpenAI 客服不会帮你重置额度**，也不补发过期或没收到的免费重置。

来源：[《How resets work in Codex》](https://help.openai.com/en/articles/20001498-how-resets-work-in-codex)。

## 常见问题

**Q1：Codex 额度是每天刷新吗？**
不是按天。Plus 是 5 小时和每周两个周期，Pro 是每周，Go 是每月。

**Q2：额度用完了，联系客服能给我重置吗？**
不能。OpenAI 支持不提供人工重置。

**Q3：买了额度，为什么还是被限制？**
先确认登录的账号和工作区对不对，再到用量记录里看额度有没有到账。负余额也可能影响之后的购买。

**Q4：Plus 和 Pro 的 Codex 额度差多少？**
Pro 各档的额度都高于 Plus，而且没有 5 小时限制，官方没有公布具体倍数。详细对比见专题：[ChatGPT Plus 和 Pro 区别](ChatGPT-Plus和Pro区别.md)。

**Q5：Free 和 Go 能用 Codex 吗？**
能用 Codex，但不包括云端任务，额度也较少。

## 去哪里买 Codex 额度

- **官方：** ChatGPT 的“设置 > 用量”。
- **第三方：** 例如 [AI Buff 的 Codex 额度](https://aibuff.app/products/p/codex-credits?utm_source=github&utm_medium=guide&utm_content=codex_buy)。我们不是 OpenAI 官方渠道，选择前请看总指南的[避坑清单](README.md#gpt-代充有风险吗需要注意什么)。

---

内容有过时或错误，欢迎提 issue。本文采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans) 许可。
