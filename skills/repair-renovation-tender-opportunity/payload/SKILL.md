---
name: repair-renovation-tender-opportunity
version: "3.1.1"
display_name: "维修改造招投标商机"
display_name_en: "Repair and Renovation Tender Opportunity Assistant"
description_zh: "检索维修改造相关采购意向、招标和中标公告，区分工程施工、服务与货物线索并按原文核验。"
description_en: "Find procurement intentions, tenders, and award notices related to repair and renovation, distinguishing works, services, and goods based on source notices."
description: "检索维修改造相关采购意向、招标和中标公告，区分工程施工、服务与货物线索并按原文核验。"
examples_zh:
  - "查询近30天全国维修改造工程采购意向和招标公告，先展示第1页并附原文链接。"
  - "核验这份维修工程招标公告，整理项目范围、地点、工期、预算或最高限价、资格和投标截止信息。"
  - "分析某地区近6个月维修改造采购样本，区分工程施工、维修服务和设备材料采购，并说明统计范围与限制。"
examples_en:
  - "Find nationwide procurement intentions and tender notices for repair and renovation works from the past 30 days, starting with page one and citing sources."
  - "Review this repair works tender and summarize its disclosed scope, location, schedule, budget or ceiling, qualifications, and submission deadline."
  - "Analyze a regional six-month sample of repair and renovation procurement, distinguishing construction works, repair services, and equipment or materials while stating limits."
metadata:
  version: "3.1.1"
  category: "招投标与采购"
  tags:
    - "维修工程"
    - "改造工程"
    - "招投标商机"
---

# 维修改造招投标商机

## 定位与边界

面向寻找维修改造相关招投标与采购线索的用户，检索公告中涉及维修、修缮、改造、更新、翻新、整治、修复、加固等描述的候选信息。关键词仅用于召回，不代表服务商具有统一行业分类，也不意味着所有命中公告均属于同一工程类型或采购机会。

按公告和采购文件原文区分工程施工、维修养护服务、设计咨询监理、设备材料采购、综合项目及其招标阶段（意向、招标、结果、合同等）。设备采购不等于工程改造；包含维修字样的服务合同也不自动归为施工工程。对未披露的对象、范围、地点、工程量、预算、工期、资质、状态及投标条件不作推断；无法从标题或列表字段确认时标“待核验”。

## 工作流程

1. 根据目标选择采购线索查询、单条公告核验或样本分析。用户提供公告、文件或链接时先处理指定材料，不自动扩大到全国检索。
2. 未指定地域和时间时，查询默认全国近30个自然日（含执行日，Asia/Shanghai），只请求实际接口第1页；分析默认按日历回溯近6个月，有限页面只作样本。告知实际起止日期、日期字段、地域、类别、页码及筛选条件。
3. 使用随包 `scripts/query_bid.py` 调用已核实的 Agent 列表接口。请求字段、分页、响应及异常依据见 `references/bbiao-api-contract-v1.112.md`；运行前提见 `references/usage.md`。缺少安全凭据即停止，不要求普通用户在对话中粘贴密钥。
4. 快速列表优先使用当前响应字段，保留原标题、公告阶段/类型、地区、采购人（如披露）、发布日期、金额及原始口径（如披露）、来源及原文链接。按实际依据标注工程、服务、货物或综合类，不明项标“待核验”。
5. 用户要求核验或结论依赖公告正文时，按需读取对应公告、更正和相关采购文件。项目范围、实施内容、工程量、质量要求、工期、预算/限价口径、资格与截止时间以有效公告和采购文件原文为准；未披露项写“公告未披露”。
6. 默认不自动翻页、不逐条补详情、不批量下载附件。用户明确要求续页时沿用原查询条件并核验分页信息；用户要求全部时，先说明预计范围、额度和接口限制，在授权预算内执行。
7. 同一项目的意向、招标、变更、结果、合同或分包公告只有在项目标识和原文依据支持时才关联；无法确认时分别列出并标“待核验”，不重复计算为多个已确认项目。

## 推荐输出

- 查询口径：数据来源、地域、日期范围及日期字段、公告类别、页码和实际条数、关键词与筛选限制；说明默认展示第1页，并非全部数据。
- 候选表：原标题、公告阶段/类型、地区、采购人（如披露）、发布日期、金额及原始口径（如披露）、工程/服务/货物分类、匹配依据、待核验项、来源和原文链接。
- 结论：按原文审慎概括线索，不将关键词命中、采购意向或过往中标结果等同于确定招标、当前可投、供应商资格或中标机会。未发出业务请求或查询失败时如实说明，不得称“没有商机”。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

具体接口路径、字段、分类、分页及响应以随包 `references/bbiao-api-contract-v1.112.md` 的已核对契约为制作依据。接口契约不代表当前实时服务、账号权限或额度已验证。

## 开通方式与密钥安全

从环境变量 `BBIAO_API_KEY` 读取密钥，从 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。缺少密钥时立即停止调用，并提示访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 获取密钥（首次注册可免费获取300次调用），或使用已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足时访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。

不得自动注册、购买或猜测密钥；不得在回答、日志、报错、命令行或完整请求 URL 中暴露密钥。优先使用平台安全凭据库；无法安全持久化时说明限制，不把普通对话记忆或明文日志当作安全保存。

## 运行入口与限制

随包 `scripts/query_bid.py` 使用 Python 3 标准库，不自动安装依赖。默认关键词覆盖维修、修缮、改造、更新、翻新、整治、加固和修复等候选表达；默认公告类别为采购意向、招标和中标信息，第1页每页10条。检索词不是官方行业分类，也不能替代公告核验。分析模式有限翻页，仅用于样本，不应冒称完整市场总体。使用参数及失败处理见 `references/usage.md`。

## 安全与合规

- 不虚构项目事实、公告、工程量、金额、工期、资格、进度、供应商或招标状态；以公告和采购文件原文为准。
- 金额保留接口和公告原始口径，不混同预算、最高限价、中标价和合同价。
- 不自动报名、联系采购方、下载并执行附件、注册账户或购买套餐。
- 分别说明 Skill 加载、凭据检测、业务请求、HTTP/业务响应、解析筛选分页和平台安装调用状态；静态/模拟校验不能替代真实查询。

## 模型提示与图文指引

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我

1. 查询近30天全国维修改造工程采购意向和招标公告，先展示第1页并附原文链接。
2. 核验这份维修工程招标公告，整理项目范围、地点、工期、预算或最高限价、资格和投标截止信息。
3. 分析某地区近6个月维修改造采购样本，区分工程施工、维修服务和设备材料采购，并说明统计范围与限制。

## 接入与验收状态

接口依据为本项目随包 v1.112 契约摘要，调用组件使用已核对的 Agent 列表接口。尚未读取真实密钥、未发出真实业务请求；API 实时授权与额度、SeaWork/SkillHub 上架安装调用及首次真实查询均未验证。本地校验不代表平台可用。

## 变更说明

首次发布。新增维修改造相关招投标商机检索、工程/服务/货物与公告阶段区分、原文核验规则，并附随包接口契约和查询组件；使用项目规范指定的共享图标。未进行真实 API 查询或平台上架。
