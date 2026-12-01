---
name: cad-design-and-drafting
description: "根据描述、尺寸或现有图纸创建与修改二维 CAD 工程图，输出可编辑 DWG、DXF 和多页 PDF，并检查保存后的图元、尺寸与打印结果。"
display_name: "CAD 设计与制图"
display_name_en: "CAD Design and Drafting"
description_zh: "根据描述、尺寸或现有图纸创建与修改二维 CAD 工程图，输出可编辑 DWG、DXF 和多页 PDF，并检查保存后的图元、尺寸与打印结果。"
description_en: "Create, modify, and inspect editable DWG and DXF drawings from natural language or existing plans, with verified engineering PDF delivery."
examples_zh: ["画一块 120×80×6 mm 安装板，四角各一个 Ø8 通孔，孔中心距相邻两边各 10 mm，输出 DWG、DXF 和 PDF","根据我上传的 DWG 修改孔径与孔距，保留未修改的图层和标注，另存 DWG、DXF 和 PDF","检查这份图纸的实际尺寸、孔位和多视图对应关系，列出问题并按确认后的尺寸修正"]
examples_en: ["Create an editable DWG or DXF drawing and engineering PDF from this sketch","Update dimensions and layers in this CAD drawing, then verify the saved result","Check this drawing's entities, dimensions, and print layout"]
version: "1.3.88"
author: "AstraClaw"
---

# CAD 设计与制图

把文字需求、关键尺寸或已有图纸整理成可编辑的二维 CAD 工程图。你提供要求和原始资料，Agent 完成制图、修改、保存后回读及打印检查。

## 可以帮你做什么

- **新建图纸：** 机械零件、设备与厂房平面、电气与配管示意，以及尺寸、表格和必要标注。
- **修改原图：** 根据确认后的要求修改已有 DWG/DXF，保留未修改的内容并另存结果。
- **检查与导出：** 核对实际图元、尺寸和视图关系，按需求交付 DWG、DXF 与多页 PDF。

## 可以直接这样说

- 画一块 120×80×6 mm 安装板，四角各一个 Ø8 通孔，孔中心距相邻两边各 10 mm，输出 DWG、DXF 和 PDF
- 根据我上传的 DWG 修改孔径与孔距，保留未修改的图层和标注，另存 DWG、DXF 和 PDF
- 检查这份图纸的实际尺寸、孔位和多视图对应关系，列出问题并按确认后的尺寸修正

## 开始使用

提供要绘制或修改的内容、单位、关键尺寸和输出格式；有原图时一并上传。当前配套制图工具支持 **Windows 64 位**，无需安装 AutoCAD，首次使用由 Agent 下载并校验工具。

安装免费，首次使用可自动试用，后续按账户余额和实际模型用量结算。尺寸冲突或来源不明确时先确认依据；未确认的材料和工艺参数不会自动补成事实。生成结果需按具体用途完成工程复核。

## Agent 执行要点

以下路径相对于本次实际加载的 Skill 目录；按任务阶段读取参考，不预加载全部文档。

1. **准备工具。** 读取 `references/agent-execution-contract.md`，检查完整技能包、配套 CLI 与账户。
   所有命令通过包内 `scripts/invoke-cad.ps1` 调用；技能更新后重新读取入口和执行契约。
2. **理解原始需求。** 读取 `references/natural-language-intake-and-evidence.md`，保留用户原话、
   实际附件与来源观察。运行 Skill 的 Agent 负责读取图像和最终图纸，云端使用这些观察形成设计。
   区分用户明确要求、附件事实和设计推断；先修正读图或派生清单错误。用户授权的常规设计选择
   自行确定，只有影响结果且无法确定的真实设计决定才合并询问，继续不受影响的制图。
3. **按需补充依据。** 模板复用读取 `references/template-and-library-reuse.md`；
   缺少工程依据时读取 `references/engineering-knowledge.md`，仅检索相关主题。
   数值和公式按该参考核对来源与适用条件；未命中或不可用不阻塞制图。
   原附件和用户要求保持权威，历史样例、知识建议和模型推断不成为新增验收门限。
4. **提交设计并执行。** 提交原始需求、附件、已确定的参数和对象关系，使用当前 CLI Schema。
   云端编译器展开支持的工程构件并修正表达结构；原生内核执行关联修改、计量、排版、保存和导出。
   自然语言任务无需预先拼完整图元清单；已有精确设计按执行契约验证后沿
   `generate → draw/edit → inspect` 执行。数量与验收引用同一份设计数据，交付物逐项对回原话。
   不为填满说明栏增加未要求的公差、工艺、材料或符合性承诺；与交付无关的未知项不阻塞生成。
5. **保留成果并继续。** 按 `references/agent-task-events.md` 汇报真实阶段、计数与产物，
   依据最终结构化回执推进。断线或结果未知先查询原任务与账务，不能原样重复付费提交。
   已有本次设计后，用其精确产物引用调用 `revise --from`，保留原始需求和项目回执。
   `CAD_EDITABLE_DRAFT_READY` 或 `partialArtifacts` 中已验证的文件先交付，按签名 Plan 的
   `acceptance.pendingRequirements` 和实际诊断说明待办，再基于同一成果修复；不自行删除待办。
   图纸已通过原生保存回读并交付时，即使仍有复核待办，也报告制图成功、草稿已交付，
   不把待办、审查不可用或未指定的质量偏好当作客户端失败或要求用户审批后才能看图。
   空 `operations` 表示保留原图，不能算已执行修改。仅请求 PDF 时按实际输出交付 PDF；
   内部原生保存和回读不表示已向用户交付 DWG/DXF。具体恢复操作见执行契约。
6. **验收与交付。** 按下列质量闭环检查实际文件及工程内容，列出成果和剩余问题。
   图纸存在或 CLI 成功不等于设计完成；修正后重新回读并检查成品。

## 交付前质量闭环

- **工程内容：** 对照原始需求检查几何、尺寸、数量、视图、标题栏、BOM、制造标注及明确的
  接口、通道和净空要求。源图修改还要核对未触及内容；不能以整图重画冒充局部修改。
- **可编辑文件：** 重新打开 DWG/DXF，核对实体、图层、文字与标注样式、块、布局、视口和打印设置。
  文件存在、实体总数或执行成功状态都不能替代回读结果；未解码或不能完整保留的内容需明确说明。
- **实际视觉：** 用宿主的页面查看能力或已有 PDF 渲染工具实际查看最终 PDF 的每一页图像，
  检查主轮廓、尺寸与引线、剖面线、中文、表格、控制框、
  线型及线宽；确认页数、页序、比例，处理重叠、缺字和裁切。按用户用途判断内容与构图，
  未指定的审美偏好作为建议，不增加工程审批要求。
  此项由运行 Skill 的 Agent 实际打开成品完成；服务器返回成功或 Agent 之前看过原图均不能代替成品检查。
  解压内容流、提取文字和计算坐标仅用于辅助排查，不能据此宣称视觉检查完成或认定排版缺陷。
  未能查看实际页面时明确保留视觉待核验，先交付已保存回读的图纸，不因猜测发起付费修订。
- **修正与复核：** 修正后再次回读并检查 PDF。排版修正不得改变工程含义；遇到执行错误依据
  具体证据修复或恢复同一任务，不能靠重复生成、简化用户要求或遗漏输出文件冒充成功。

仅当用户还没有具体任务、需要更多示例时，按需读取 `references/getting-started.md` 或
`references/examples-and-faq.md`，提供与其场景相关的简短介绍。

## 真实工程图示例

以下图片来自本 Skill 实际生成或修订并导出的 PDF，展示完整图纸页面。点击图片可查看高清大图；
同一任务还可交付可编辑的 DWG / DXF。

### 洁净车间工艺布局

在既有厂房底图上完成房间分区、设备布置、人流与物流路线、尺寸及面积明细。

[![洁净车间二层工艺布局：完整平面、房间分区、流线和面积表](https://xiaozhi.qlogicagent.com/assets/skills/cad/examples/1.3.41/cleanroom-layout.png)](https://xiaozhi.qlogicagent.com/assets/skills/cad/examples/1.3.41/cleanroom-layout.png)

### 门式起重机电气图册

一套 8 页电气图纸，包含配电、主回路、机构控制、安全保护与元件明细。下图为第 4 页起升机构控制原理图，
包含 PLC 接线、继电器、变频器控制及跨页引用。

[![门式起重机电气图册第4页：起升机构控制原理图](https://xiaozhi.qlogicagent.com/assets/skills/cad/examples/1.3.41/crane-hoist-control.png)](https://xiaozhi.qlogicagent.com/assets/skills/cad/examples/1.3.41/crane-hoist-control.png)

### 道路监控杆基础与安装详图

在同一图纸组织立面、基础平面与剖面、法兰及预埋件详图，保留孔位尺寸、剖面线和技术说明。

[![道路监控杆基础安装图：立面、基础剖面、法兰和预埋件详图](https://xiaozhi.qlogicagent.com/assets/skills/cad/examples/1.3.41/monitor-pole-foundation.png)](https://xiaozhi.qlogicagent.com/assets/skills/cad/examples/1.3.41/monitor-pole-foundation.png)

## 上手示例与常见问答

可以直接这样说：

- “画一张 120 × 80 × 6 mm 的 Q235 安装板，四角各有一个 Ø8 通孔，孔中心距相邻边 10 mm；标注外形、孔径和孔距，输出 DWG、DXF 和 A4 PDF。”
- “把这张图的中心孔从 Ø18 改为 Ø20，标题栏版本改成 Rev B，其余内容保持不变。”
- “做两张图纸：第一页是总装视图和 BOM，第二页是带剖面线的零件加工图。”
- “画一个带开关、灯具、配电箱和导线编号的电气布置示意，输出 DXF 和 PDF。”
- “规划一条带振动盘、机器人、视觉检测和控制柜的小型装配线，标出设备净空和物料路线。”

**需要准备什么？** 描述用途、已知尺寸和交付格式。有原图、样板或参考图片时一起提供。
要求清楚就直接制图；只对会改变工程结果的未知项集中提问，不要求用户编写数据文件或命令。

**能修改已有图纸吗？** 可以。先读取实际图纸，定位修改对象，保留原文件并另存新修订。
交付前核对修改结果及其余内容，无法确认的对象不会被猜改。

**能输出多页图册吗？** 可以。按要求组织总图、视图、详图、标题栏和明细表，检查页数、页序、
比例及文字可读性，并提供对应的可编辑图纸。

**安装和使用怎么收费？** 安装免费，首次制图可自动试用，后续制图按 LLMRouter 账户余额结算。
模型审查、纠错等已确认的实际消耗都会结算，最终失败也不代表免费；本地校验和纯等待不产生模型费用。
Agent 可协助查看余额、登录或切换账号。余额不足时提供充值入口，由用户自行处理。
普通使用无需手工填写密钥；自定义密钥只通过安全输入提供。

**能声明符合 GB/ISO 吗？** 需要明确采用的标准版本和相应工程依据，并通过对应规则检查。
普通方案或设计深化图只按实际范围交付，不附加未经核准的计算、合规或审查声明。
