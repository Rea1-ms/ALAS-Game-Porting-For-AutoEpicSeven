---
name: alas-game-porting-for-autoepicseven
description: >
  Load when the user asks to develop, port, debug, review, or test AutoEpicSeven/E7 automation: ALAS state loops, pages/routes, assets/cropping, OCR, server/language dispatch, config visibility, scheduling, event announcements/calendars/archival, redeem code tracking, offline replay, coverage, uv dependencies, CI, or commit messages. Also load for explicit $alas-game-porting-for-autoepicseven requests. Do not use for Epic Seven gameplay advice, unrelated Python/testing projects, or standalone Alasio/frontend migration.
---

# AutoEpicSeven ALAS Game Porting

Version: 0.9 (2026-11-06)

把 AutoEpicSeven 当作已经成熟的 E7 自动化项目直接开发。先读当前仓库代码、git 差异和本 skill 的参考资料。

## 技能维护与同步

- 本技能的主文件、参考资料及配套文件统一先在独立技能仓库维护。本机源码目录为 `D:/Files/Skills/alas-game-porting-for-autoepicseven`（独立技能目录）；其他机器先确认其独立源码位置。
- `.cc-switch/skills/`（用户安装目录）、`.agents/skills/`（代理技能目录）及其他已安装副本只用于加载或同步，不在这些目录单独维护规则。业务代码仍只修改当前项目工作树。
- 修改前比较独立源码与已识别安装目标的文件、版本状态和链接关系；已有差异先核对内容，把仍有效的修改合并回独立源码，再完成本次修改，不凭时间或版本号直接覆盖。
- 源码检查完成后，再同步到已识别的安装目标；链接指向同一目录时只同步实际目标。只更新技能文件，保留 `.git`（版本元数据）、编辑器配置和无关文件。逐项核对文件清单与内容一致，未完成的目标明确说明。
- 项目通过 Git submodule（Git 子模块）引用具体提交，正常检出会显示完整文件。需要更新引用时，按本次授权先在独立仓库提交，再更新子模块引用。

## Always Read

- `references/autoepicseven-rules.md`：仓库硬约束、资产、OCR、页面、分服、测试与调度规则。
- 本文件的任务路由和状态循环底线。
- 修改业务、识别、页面、测试或工作流时，读取 `references/offline-testing.md`（离线测试与验收），再核对当前工作树的 `TESTING_PLAN.md`（总计划）、`testing_records/`（日期记录）、统一入口与清单；用户没要求写测试也适用。

## Task Routing

| 当前工作 | 还要读取 |
| --- | --- |
| 新增或重写任务、交互流程 | `references/asset-task-conventions.md`、`references/task-checklist.md`、`references/state-loop-bible.md`、`references/development-lessons.md` |
| 审核状态循环、死循环、点击时序、点击未生效或恢复反复卡住 | `references/state-loop-bible.md`、`references/development-lessons.md#点击间隔与未生效请求`、`references/development-lessons.md#重复分支与恢复往返`；涉及选择或领奖时读取 `references/recognition-and-decision.md`（识别与决策经验） |
| 新增页面、修改路由、按服务器注册页面 | `references/wiki-guidance.md` 的 Page/UI 与多服务器章节、`references/autoepicseven-rules.md` 的页面与分服章节、`references/development-lessons.md` 的页面与跨模块跳转章节 |
| 新增或调整 assets、命名、目录或颜色/模板识别 | `references/asset-task-conventions.md`（目录调整先读“分文件夹规则”）、`references/wiki-guidance.md` 的识别章节、`references/development-lessons.md` 的识别经验 |
| 清理重复或闲置 assets（识别资源） | `references/asset-archive-tool.md`（素材暂存工具）、`references/asset-task-conventions.md`；确认消费方和属性依赖后预览、移动、校验，定向生成包装 |
| 从截图切图、修改区域、多帧或配方重放 | `references/asset-crop-tool.md`（工具入口与用法）、`references/asset-task-conventions.md` 的分文件夹规则；先确定功能子目录，再预检、保存和定向生成包装 |
| 定位任务入口、实现文件或 asset 来源 | `references/asset-task-conventions.md` 的入口检索与反向定位章节 |
| OCR（文字识别）、重复识字、长名、资源栏或语言问题 | `references/autoepicseven-rules.md` 的 OCR 章节、`references/development-lessons.md` 的 OCR 经验、`references/recognition-and-decision.md#静态姓名与动态面板复用`、`references/recognition-and-decision.md#长名与相邻属性分开排查` |
| 棋盘边框缺失、占格不全或下场后无法放回 | `references/recognition-and-decision.md#定位锚点与完整占格`、`references/development-lessons.md#重复分支与恢复往返`；按 `references/offline-testing.md` 验证完整往返 |
| 战败回合不变、短暂结果漏拍 | `references/recognition-and-decision.md#战斗返回与生命变化`、`references/offline-testing.md`；先核对本次战斗及完整返回证据 |
| 滚动漏读、偏好回退、未决策略与禁用分支、分阶段预算、集合属性决策、领奖或结果采样 | `references/recognition-and-decision.md`（识别与决策经验）、`references/offline-testing.md`（离线测试与验收） |
| 活动公告巡查、兑换码记录、活动与赛季时间表、分服对齐或过期玩法归档 | `references/activity-maintenance.md`（活动维护）；巡查先看官方来源及“兑换码记录”，涉及配置显隐时同时读 `references/wiki-guidance.md#配置项显示与隐藏` |
| 新增任务配置、调整选项显示或隐藏、GUI（图形界面）、调度入口 | `references/task-checklist.md` 的配置章节、`references/wiki-guidance.md#配置项显示与隐藏`（先区分固定隐藏、字段联动与整项任务入口） |
| 修复识别、流程问题；新增测试、样本、回放或覆盖率 | `references/offline-testing.md`、`references/development-lessons.md`，按统一入口验证 |
| 安装环境、运行与开发依赖分组、uv（依赖管理工具）或锁文件维护 | `references/dependencies.md`（依赖约定）；依赖或工作流实际变更同时读离线规范 |
| 测试依赖、云端工作流、失败报告或迁移验收 | `references/offline-testing.md` 的入口、报告及云端章节，核对当前工作树实际实现 |
| 拆分验收计划、整理日期记录、文档索引或临时占位 | `references/offline-testing.md#验收文档整理`（归档与引用规则）；只改说明时检查文档，不重跑游戏回归 |
| 新增、移动或整理开发工具、截图辅助与一次性脚本 | `references/dev-tools.md`（工具分类与新增规则）；涉及测试入口时同时读离线规范 |
| 拟写提交说明或准备提交 | `references/autoepicseven-rules.md#提交信息`，先核对实际差异与已有提交风格 |
| 维护、同步或验收本 skill（技能） | 先按“技能维护与同步”确认独立源码与安装目标，再读 `references/skill-evals.md`；先固定题目与判据，再改规则，分开记录静态检查与模型验收 |
| 其他 AutoEpicSeven 开发 | 扫描所有参考文件标题，只读取与当前任务直接相关的章节 |

## Execution Defaults

1. 确认当前目录和 git worktree。代码只改当前 worktree，不向原始文件夹写业务代码。
2. 先读当前实现、相关 assets 调用和 git 差异，再定义输入页面、输出页面、成功状态、异常状态和服务器范围。涉及列表选择、资源、集合属性或结果采样时，读取 `references/recognition-and-decision.md`（识别与决策经验），分清完整输入、用户偏好、硬资源限制、已允许的回退和动作完成证据。
3. 新功能在当前 worktree（工作树）的 `tasks/<task>/` 下建立同名实现文件；正式离线用例和精选脱敏样本放当前工作树 `tests/` 并纳入版本控制。旧 `test/` 只保留历史副本及手动调试，继续忽略，不向其他工作树写正式测试；切图工具的手动采样按其现有路径保存。
4. 实现交互时使用截图优先的单层状态循环；顺序固定为退出状态、点击/动作状态、通用处理器。
5. 新增或调整源图先按 `references/asset-task-conventions.md` 的分文件夹规则确定完整模块路径，再读 `references/asset-crop-tool.md`，已有截图默认使用无界面切图预检，直接保存到目标子目录并按模块生成包装。缺少可靠截图才停止并提醒用户补充；不隐藏缺失资产，不手改包装文件，不运行会删除旧文件的全量生成。
6. 清理重复或闲置素材时读取 `references/asset-archive-tool.md`，允许调用当前工作树的暂存工具将源图移出素材目录；完成内容校验、定向生成和相关回归。
7. 配置定义只改 YAML（配置源文件）和 `config_manual.py`（手动配置）。选项显示或隐藏的依赖优先复用统一隐藏规则，见 `references/wiki-guidance.md#配置项显示与隐藏`。运行 config updater（配置生成器）前必须请求用户批准。
8. 修改识别、规则或流程时复用或补充有意义的回归用例；更新分类、样本引用和必要的运行器白名单，先列出确认，再用统一入口运行。自动入口只用模拟设备，不读取真实账号配置。实机调试独立手动执行，遵守本次授权。
9. 开发工具先按 `references/dev-tools.md`（工具分类与新增规则）确定归属，不在工具根目录堆放脚本，已完成的历史迁移等一次性脚本及专属测试归档到忽略缓存，正式测试不依赖缓存。修改后运行定向静态检查和差异格式检查。不能运行的验证要明确说明。
10. 拟写或执行提交时读取 `references/autoepicseven-rules.md#提交信息`，按最终差异使用大写类型前缀和英文动词短语；验证只写实际结果，遵守已有提交与推送分工。

## State Loop Baseline

- **所有游戏流程必须由当前截图中的正面状态驱动：每轮先判断退出，再处理可操作状态；条件满足就在本轮退出或执行对应动作。**
- 循环首部必须获取新截图，并用 `skip_first_screenshot` 复用调用方已有截图。
- 独立调用前准备首帧：离线测试使用公共辅助注入模拟帧；手动实机运行才执行设备截图。
- 退出只使用正面、无副作用的状态判断；不要用负面条件、点击语句或 handler 作为退出判据。
- **interval（点击间隔）只约束同一动作的重复点击。** 新状态中不同动作的首次点击条件满足就执行；纯退出和完成判断每帧检查。2/3/5 秒仅为同动作重试间隔示例，取值按具体流程验证。
- 等待必须对应尚未成立的必要页面、字段或几何证据；判据明确具体对象与变化，证据成立即推进。业务计时器只承担同动作限频或异常等待上限，框架截图采样节奏单独保留。
- `handle_*` 只返回 bool；仅当确实执行了会改变画面的操作时返回 True。
- 可预期的短子状态使用局部 Timer 或重试上限；长动画和战斗主循环不强加短超时。
- 默认保持一个顶层状态循环。确需嵌套时，子循环必须退出到父循环能够识别的状态，并写清原因。
- 反复修复、容易回归的状态变量和时序判断必须写详尽英文注释，说明不变量及失败模式。

完整原文与反例见 `references/state-loop-bible.md`。

## Known Gotchas

- 开发组默认随项目安装；仅装开发组会缺少运行依赖，安装预演也不代表环境或回归已验证。
  -> `references/dependencies.md`（分组、锁文件与验证范围）
- 普通和恢复入口统一遵守“状态确认即处理”：各动作独立限制自身重试，其余状态和退出判断持续参与当前帧判定；点击请求与目标确认分别记录。
  -> `references/development-lessons.md#点击间隔与未生效请求`、`references/development-lessons.md#重复分支与恢复往返`
- 姓名、动态面板和待确认动作分别保存；局部字形可复用不等于旧刻印、旧坐标或旧余额可以授权操作。
  -> `references/recognition-and-decision.md#静态姓名与动态面板复用`
- 固定边框缺失时核对当前完整控件，不把满员当定位前提；下场成功还要验证识名、放回与原阵容恢复。
  -> `references/recognition-and-decision.md#定位锚点与完整占格`、`references/offline-testing.md#4-样本和回放`
- 卡片边缘裁切不等于字段裁切；在限制截图边界之前分别检查必要字段是否完整。
  -> `references/recognition-and-decision.md#完整字段与滚动边界`（字段完整性）
- 合法数字也可能来自错误资源；零值不是缺失，局部集合不能代表整体，旧读数需要核对上下文与有效期。
  -> `references/recognition-and-decision.md#资源含义与零值`（资源语义）、`references/recognition-and-decision.md#完整集合与比例读数`（集合完整性）、`references/recognition-and-decision.md#上下文缓存与待确认动作`（读数期限与待确认动作）
- 先区分偏好名单与必须满足的选择范围；用户允许回退时，要处理目标不可负担及到搜索终点仍无目标的情况。
  -> `references/recognition-and-decision.md#偏好选择与资源内回退`（选择与回退）
- 能支付第一步不代表后续预算足够；必领奖项、不同结果页和完整新阶段选项也要单独确认。
  -> `references/recognition-and-decision.md#多阶段预算与实际扣费`（阶段预算）、`references/recognition-and-decision.md#领奖与结果采样`（领奖与采样）

- 活动有日期不等于对应服务器已有自动流程；时间表、界面选项和执行支持范围一起核对，结束也按服务器分别判断。
  -> `references/activity-maintenance.md`（活动维护）

- 切图工具的实机入口即使预检也会连接设备；采样目录不是正式测试集，生成包装默认按模块过滤。
  -> `references/asset-crop-tool.md`

- 空计数原图的非黑边界可能只有一个标记；先核对真实数字的完整范围，再保存 `.AREA`（识别区域）属性，不手改包装。
  -> `references/asset-task-conventions.md#5-frame-与属性覆盖`
- 未决优先级、明确禁用与临时不可用分别处理；按策略源判断是否暂停，禁用分支仍参与完整识别。
  -> `references/recognition-and-decision.md#未决策略与禁用分支`

- 新测试文件不会仅因位于 `tests/` 就进入默认集；必须登记白名单并通过列出命令确认。缺样本或模型不能跳过，断言不能放宽。
  -> `references/offline-testing.md#3-新增或修复一个问题`
- 模拟点击不代表画面变化或付款成功；重复帧、余额延迟和禁止动作都要明确断言。
  -> `references/offline-testing.md#4-样本和回放`
- 主循环回放不能绕过生产动作间隔；先复用可推进时钟，再明确安排重复帧和正面终态。
  -> `references/recognition-and-decision.md#回放与证据范围`（真实计时与输入证据）
- 本机通过或写好工作流不等于云端已验证；覆盖率只声明实际统计范围。
  -> `references/offline-testing.md#7-覆盖率环境与云端`

- assets 语言与 OCR 模型语言是两套系统；`global_cn` 不能传给 OCR。
  -> `references/autoepicseven-rules.md#ocr-语言`
- 固定位置只判亮灰优先 `match_color()`；先定位再判色使用 `match_template_color()`。
  -> `references/autoepicseven-rules.md#颜色与模板匹配`
- 稀有动画不能独自承担业务计数；用可继续、可返回和已耗尽等已验证状态推进，确认进入下一轮后才重置结果记录。
  -> `references/development-lessons.md#重复操作与结果确认`
- 恢复上限不等于硬容量；先核对计数器含义，不统一套用 `value <= total`（当前值不得超过上限）。
  -> `references/development-lessons.md#ocr-与资源采集`
- 跨模块页面跳转优先 `ui_goto(Page)`，不要复用依赖隐含页面上下文的私有入口方法。
  -> `references/development-lessons.md#页面与跨模块跳转`
- 页面识别成功不等于入口已定位；同服多模板不会在直接点击时自动选中。排查导航错点时，先检查路由是否实际匹配入口。
  -> `references/development-lessons.md#导航直接点击与多模板入口`
- 修改函数名、变量名或类名时，不执行全仓批量替换；汇总重命名映射并交给用户用 IDE 处理。
  -> `references/autoepicseven-rules.md#编辑边界`

## Validation Loop

1. 运行针对改动文件的 ruff 检查；有错误就先修第一个真实问题，再重跑。
2. 运行 `git diff --check`，确认 LF、空白和补丁格式正常。
3. 按 `references/offline-testing.md` 运行统一入口中的目标用例与相关测试集；入口、依赖或工作流变更再验证默认全集及负向检查。准备失败不能改成跳过。测试需要权限时按实际限制请求批准；用户负责安装或推送时保留该分工。
4. 页面或分服注册有改动时，在独立子进程中检查国服、国际服中文和英文的导入、页面扫描与寻路；服务器在业务导入前初始化。
5. 最多连续修复三轮同类失败；仍失败时保留日志和截图，说明阻塞状态，不用宽泛 fallback 掩盖错误。

## Completion Checklist

- [ ] 涉及技能修改时，先在独立源码完成并检查，再同步已识别安装目标；有效差异已合并，文件清单与内容一致，提交引用状态另行核对
- [ ] 涉及依赖时，已区分运行与开发组，同步配置和锁文件，核对两种安装命令，并分别记录预演、实际安装与回归范围
- [ ] 开发工具已按用途归类，入口与技能引用同步，一次性脚本和运行产物未进入正式工具目录
- [ ] 当前 worktree、服务器范围、页面进出和成功条件已确认
- [ ] 涉及识别或选择时，已核对字段完整性、资源含义、完整集合、上下文与缓存期限，以及用户允许的回退和后续预算
- [ ] 素材清理已通过暂存工具移动并校验，其他文件未删除；没有手改生成文件或隐藏缺失 assets（识别资源）
- [ ] 涉及切图时，已确认功能目录与同名图组归属，核对预检路径、冲突与样本隐私，定向生成包装，并用真实截图验证正反例
- [ ] 状态循环以当前帧的正面证据驱动；退出判断无副作用，已确认可操作的状态在本轮立即处理
- [ ] 各动作独立限频；上一动作间隔尚未结束时，下一动作与正面退出仍按当前帧立即处理；目标确认结束旧重试，恢复路径及读数变化边界已有对应回放
- [ ] OCR 显式使用规范化语言，assets 仍由 server.lang 选择
- [ ] 页面节点、路由、返回关系和入场后弹窗状态已覆盖
- [ ] 配置源、调度顺序、aes.py 入口和 i18n 按任务需要完成
- [ ] 涉及活动更新时，已核对共享日期、分服支持、时间图、选项显隐与完成后停止复查；归档不清空历史记录
- [ ] 对应正式用例在当前工作树 `tests/`，分类、样本和运行器登记一致，统一入口可列出并执行
- [ ] 所选用例全部通过且零跳过；失败可定位到预期、实际及相关样本，未验证项有明确记录
- [ ] 临时产物与账号配置保持忽略；覆盖率和云端结果没有超出实际证据
- [ ] 日志足以解释失败位置，脆弱状态有详尽英文注释
- [ ] 涉及提交时，说明与最终差异一致，标题符合提交信息规范，验证结果真实且未混入无关文件
