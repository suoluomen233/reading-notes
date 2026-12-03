# 读书笔记 · 现代读法

七本书的读书提纲，外加一套整合它们的《个人认知操作系统 v1.0》。每篇统一为 **论点 → 原文 → 今证 → 结论** 四层结构，每个论点一个模块。

全部为单文件 HTML，零外部依赖，断网可直接打开；桌面端按右下角打印机图标可另存 A4 PDF。

## 目录

| # | 篇目 | 原作 | 说明 |
|---|---|---|---|
| 01 | [黄帝内经](docs/huangdi-neijing.html) | 素问 · 灵枢 | 天人相应、阴阳平衡、治未病、脾胃为本、五劳所伤等 12 论 |
| 02 | [易经](docs/yijing.html) | 周易 · 系辞 · 十翼 | 时与位、亢龙有悔、穷则变、履霜坚冰至等 12 论 |
| 03 | [道德经](docs/daodejing.html) | 老子 | 道法自然、无为而治、上善若水、知足知止等 12 论 |
| 04 | [个人认知操作系统 v1.0](docs/cognitive-os-v1.html) | 综合 | 100 个思维模型、30 条偏误、四档决策 SOP、50 条原则、复盘模板、30 天上手计划 |
| 05 | [原子习惯](docs/atomic-habits.html) | James Clear | 身份认同、四定律、习惯叠加、两分钟规则、环境设计 |
| 06 | [原则](docs/principles.html) | Ray Dalio | 五步流程、痛苦+反思=进步、创意择优、可信度加权 |
| 07 | [高效能人士的七个习惯](docs/seven-habits.html) | Stephen Covey | 七个习惯、情感账户、关注圈/影响圈、P/PC 平衡 |
| 08 | [富兰克林自传](docs/franklin-autobiography.html) | Benjamin Franklin | 十三美德、每日打卡、Junto 读书会、仿写练笔 |
| 09 | [普通人一生实用硬技能指南](practical-skills/) | 综合 | 十章·10 篇单页：自重训练、自我松解、水电排障、车辆点检、烹饪四元素、配料表、自动化、检索核查、现金流底线、非对抗维权 |

入口页：[index.html](index.html)

## 实用硬技能 · 十章单页

栏目入口：[practical-skills/](practical-skills/) ｜ 每章均可单独打开、单独收藏、单独打印为 PDF。

| # | 篇目 | 原作 | 单页 |
|---|---|---|---|
| 01 | 渐进式自重训练与关节强化 | 《囚徒健身》· 保罗·威德 | [打开](practical-skills/01-prison-fitness.html) |
| 02 | 痛点非病灶：体态失衡与自我松解 | 《疼痛消除》| [打开](practical-skills/02-pain-relief.html) |
| 03 | 家庭水电排障与五金通用法则 | 《家庭维修全书》| [打开](practical-skills/03-home-repair.html) |
| 04 | 车辆行前点检与日常机械养护 | 《精通摩托车骑行》| [打开](practical-skills/04-motorcycle-riding.html) |
| 05 | 脱离菜谱的四大底层烹饪元素 | 《盐脂肪酸热》| [打开](practical-skills/05-salt-fat-acid-heat.html) |
| 06 | 看穿包装营销：配料表与营养成分表 | 《吃的真相》| [打开](practical-skills/06-food-truth.html) |
| 07 | 消除重复劳动：轻量级自动化与微工具 | 《Python 编程快速上手》| [打开](practical-skills/07-python-automation.html) |
| 08 | 精准检索与过滤情绪噪音的核查术 | 《学会提问》| [打开](practical-skills/08-asking-questions.html) |
| 09 | 极简现金流底线与「安全感账户」 | 《小狗钱钱》| [打开](practical-skills/09-money-for-kids.html) |
| 10 | 日常契约审视与非对抗性维权沟通 | 《沃顿商学院最受欢迎的谈判课》| [打开](practical-skills/10-negotiation.html) |

## 使用

```bash
# 本地打开
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

或直接双击任意 HTML 文件，浏览器即可阅读，无需联网。

## 说明

- 中国经典引用通行本原文并标注章节；西方著作的"原文"层为通行中译本核心观点，个别条目为意译，已在出处标注。
- 各篇均为读书提纲与生活化解读，**不替代原书**，也不构成医疗、投资或法律建议。
- 《个人认知操作系统》中的案例为公开案例，阈值与时段为默认值，可按自身情况替换。

## 部署到 GitHub Pages

仓库 Settings → Pages → Source 选择 `main` 分支、`/ (root)`，保存后访问 `https://<用户名>.github.io/<仓库名>/`。
