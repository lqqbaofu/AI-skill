---
name: weekly-review
description: 当用户要做周复盘、关掉悬着的事、盘查停滞的项目与承诺、把个人系统恢复到「可信」状态、重启断掉的复盘习惯，或说「/cs:weekly-review」时使用。按 David Allen 的三阶段循环走——清空（GET CLEAR）、对齐现状（GET CURRENT）、打开思路（GET CREATIVE），配三个确定性脚本：清点未闭环事项、按缺失项卡清单、给承诺健康度打 0–100 分。
argument-hint: "[可选：要盘查的目录或笔记路径]"
license: MIT
metadata:
  version: 1.0.0
  build_pattern: "Path-B 仪式型技能——保留 GTD 周复盘循环，另加确定性的扫描/卡关/审计脚本"
  distinct_from: "reflect（针对单次对话的反思，不是周期性动作）；capture（把东西收进系统的入口，不是维护系统的复盘）；project-management 的迭代回顾（团队仪式，不是个人系统的可信度审计）"
---

# 周复盘 —— GTD 循环 → 让人信得过的系统

> **可移植性：** 以推理为主的技能，只带 3 个 Python 标准库脚本。不调用外部 API，脚本里也没有 LLM 调用。Claude Code CLI 和 Claude.ai 网页版都能跑。脚本负责清点和卡关，思考的部分由 Claude 和用户来做。

## 这个技能做什么

个人系统只有被定期复盘才可信——David Allen 把周复盘叫作整套方法的关键成功因素。本技能按顺序走三个阶段，并且只要「对齐现状」那五步里还有一步没交代清楚，就绝不判定复盘完成。证据先行：先去工作区里扫出悬着的事，再让用户回忆，因为「别信记忆」正是这套方法的核心主张。

## 阶段一 —— 清空（第 1–3 步）

把散落的东西收拢，逐个收件筐清到零（只澄清、不动手——超过两分钟的事一律变成「下一步行动」），再做一次头脑清空。从证据开始：

```bash
# 清点未闭环事项：没勾的复选框、TODO/FIXME 标记、久未改动的文件
python scripts/open_loop_scanner.py --dir ~/notes --stale-days 14
```

扫出来的每一件事都要归到一个清单里——下一步行动、等待他人、将来/也许、或者直接扔掉。

## 阶段二 —— 对齐现状（第 4–8 步，全部必做）

过一遍下一步行动清单（做完的勾掉、死掉的删掉）、上一个日历（错过的承诺要变成行动）、接下来的日历（提前准备，而不是被动接招）、等待他人清单（去催或放弃），以及每个项目是否都恰好有一个下一步行动。然后老老实实卡关：

```bash
python scripts/weekly_review_gate.py --list   # 显示带编号的十步清单
python scripts/weekly_review_gate.py --done "1,2,3,4,5,6,7,8" --skip "9:还没有将来/也许清单"
```

卡关脚本会算出完成百分比、点名每一个缺失步骤，并以退出码 0（完成）或 2（未完成）返回。**只要有一个「对齐现状」的步骤没做也没标注跳过，一律判定为未完成。**

## 阶段三 —— 打开思路（第 9–10 步）

过一遍「将来/也许」（激活、保留或砍掉），趁着脑子清楚记下新想法，然后审计整个承诺盘：

```bash
python scripts/commitment_auditor.py --input commitments.json
```

它会标出「停滞」「没有下一步」「可归入将来/也许」三类，打印健康度公式和分数，并给出「健康 / 漂移 / 过度承诺」的结论。复盘结束时，落一个明确的下一步行动。

## 脚本

| 脚本 | 作用 |
|---|---|
| `scripts/open_loop_scanner.py` | 清点一个目录下没勾的复选框、TODO/FIXME 标记和久未改动的文件；给分组计数和每处位置；支持 `--json`。 |
| `scripts/weekly_review_gate.py` | 十步三阶段清单；支持 `--done`/`--skip`/`--list`；输出完成百分比 + 缺失项 → 完成（退出码 0）/ 未完成（退出码 2）。 |
| `scripts/commitment_auditor.py` | 标出停滞和没有行动的承诺，按其公式算出 0–100 健康分 → 健康 / 漂移 / 过度承诺。 |

## 参考资料

- [`references/gtd_weekly_review_canon.md`](references/gtd_weekly_review_canon.md) —— 为什么周复盘是关键成功因素；三阶段结构；节奏纪律（7 个来源）
- [`references/open_loop_psychology.md`](references/open_loop_psychology.md) —— 蔡格尼克效应、计划制定研究、注意力残留：为什么悬着的事会持续耗注意力（6 个来源）
- [`references/review_cadence_design.md`](references/review_cadence_design.md) —— 关注视野分层、习惯锚定、时间盒、失败模式、断档后如何重启（7 个来源）

## 资产文件

- [`assets/weekly_review_checklist.md`](assets/weekly_review_checklist.md) —— 可填写的三阶段清单
- [`assets/example_weekly_review.md`](assets/example_weekly_review.md) —— 一次完整走完的复盘示范（扫描 → 清单 → 卡关 → 审计 → 下一步行动）

## 规则

- 「对齐现状」五步全部必做；只有写明理由才能跳过，而且卡关脚本照样会点它的名。
- 绝不自己给自己发合格证——结论由卡关脚本给，如实转达它的退出码，不许美化。
- 只澄清不动手：复盘过程中超过两分钟的事一律变成下一步行动，不当场偏航去做。
- 时间盒 60–90 分钟；超过两小时就老实地把已完成的部分卡关，剩下的另排时间。
- 习惯断了就用一次更短的流程重启，不带一丝罪感——复盘是维护，不是审判。

## 和别的技能怎么区分（别拿错兄弟）

- **`productivity/reflect`** —— 对一次对话或一件工作做一次性反思。周复盘是针对整个系统的周期性动作。
- **`productivity/capture`** —— 收集漏斗（把脑子里的一股脑倒出来 → 变成行动）。收集是在喂系统，本复盘是让系统保持可信。
- **`project-management` 的迭代回顾** —— 团队围绕共同迭代开的会。这里是个人系统的可信度审计。

---

**版本：** 1.0.0 · **构建模式：** Path-B 仪式型技能——保留 GTD 周复盘循环，另加确定性的卡关/扫描/审计脚本。
