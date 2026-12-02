# 查询脚本使用说明

## 运行前提

- 运行环境提供 Python 3；脚本仅使用标准库，不自动安装依赖。
- 通过安全凭据机制配置 `BBIAO_API_KEY`；可选配置 `BBIAO_SERVER_URL`，默认地址为 `https://gate.gov-bid.com`。脚本不自动注册，也不读取普通对话中粘贴的密钥。
- 默认查询命令：

```text
python scripts/query_bid.py query
```

默认使用 Asia/Shanghai 近30个自然日、全国、第1页、每页10条；类别为采购意向、招标和中标信息。检索词覆盖维修、修缮、改造、更新等候选表达，采用“|”作为或检索；词语召回不是官方行业分类，结果需按公告原文筛选。

## 参数与模式

可设置 `--area`、`--keyword`、`--include`、`--exclude`、`--company`、`--classes`、`--start-date`、`--end-date`、`--page`、`--page-size`。起止日期须成对提供。已核对的 Agent 列表接口每页最多20条，首页默认10条。明确续页时沿用原日期及查询条件，并核对有效 `hasNext`。

近6个月有限分析示例：

```text
python scripts/query_bid.py analysis --area 江苏
```

分析模式默认回溯6个日历月，单批最多5页，仅为样本，不代表全量总体。

只显示请求计划，不联网、不读取密钥：

```text
python scripts/query_bid.py query --dry-run
```

真实密钥不得出现在命令行参数、普通对话、日志或完整请求 URL 中。

## 输出和失败处理

脚本输出 JSON。`query_executed=false` 或 `requests_attempted=0` 表示没有发出业务请求；`dry-run` 只显示请求计划。只有 HTTP、已知业务状态、数据结构和分页字段均通过检查，才把响应作为有效查询结果；成功空列表和错误响应严格区分。

鉴权、权限、额度或参数错误直接停止；只读网络临时失败最多补试1次。结构异常由维护方检查，不猜测新字段。出现部分成功时说明已经取得和未取得的页面范围。

## 接口依据

接口路径、字段、分页、响应和解析边界见同目录 `bbiao-api-contract-v1.112.md`。该契约依据本地 v1.112 接口资料整理，不证明服务实时可用、账户已授权、额度充足或平台已安装。本版本未执行真实业务查询。
