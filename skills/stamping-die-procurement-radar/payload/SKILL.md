---
name: stamping-die-procurement-radar
version: "1.0.0"
display_name: "冲压模具招投标商机查询"
display_name_en: "Stamping Die Opportunity Search"
description_zh: "发现冲压模具招采线索，依据公告区分模具设计制造、维修及冲压件采购。"
description_en: "Find stamping die procurement leads, distinguishing die design, manufacture, repair and stamped parts using source notices."
description: "面向冲压模具相关企业查询招采公告及结果；默认全国近30个自然日查询第1页，按需核验，分析默认近6个月有限样本。"
examples_zh:
  - "查全国近30天冲压模具采购公告，先看第1页。"
  - "查江苏冲压模具项目，区分模具制造、维修和冲压件采购。"
  - "分析近6个月冲压模具采购公告的地区分布，说明样本范围和限制。"
examples_en:
  - "Find nationwide stamping die procurement notices from the past 30 days, starting with page one."
  - "Find stamping die projects in Jiangsu, distinguishing die manufacture, repair and stamped parts procurement."
  - "Analyze the regional distribution of stamping die procurement notices over six months, stating sample limits."
---

# 冲压模具招投标商机查询

## 定位与边界
面向冲压模具设计、制造、供应及维修企业发现招采线索。依据公告区分冲压模具设计制造、试模调试、改造维修、模具零部件和冲压件加工采购；冲压设备、单独冲压件或其他工艺模具采购不自动等同冲压模具采购，范围不明标待核验。综合项目只标注已证实的模具分项，不将整包金额当模具金额。采购意向是早期线索，候选公示及成交结果不等于开放投标。

## 查询与核验
1. 优先处理用户指定材料或链接，不自动扩大检索。普通查询未指定地域、时间时，按 Asia/Shanghai 动态计算全国近30个自然日（含当日），以公告发布时间查询第1页、每页10条。使用 `冲压模具|冲压模|冲模|五金冲压模具` 初筛；按用户需要增加冲裁模、拉深模、级进模等具体词，并结合上下文核实是否为冲压模具及实际采购内容。用户指定关键词时替换默认关键词，不擅自追加。关键词不保证相关性或完整覆盖；依据已核实接口、任务和权限选择公告类别，不默认拆分多次请求。
2. 先用列表已有字段呈现原始标题、地区、采购人、公告类型、发布时间、金额及其口径、原文链接、匹配依据、采购阶段及已证实的模具类型、设计制造、维修和零部件或冲压件范围。字段不足标“待核验”，未读正文不写“公告未披露”。说明实际地域、起止日期、日期字段、类别、页码、返回及筛选后条数，并说明“本次默认展示第1页，并非全部数据”，不为凑数自动续页。首页日期集中时说明其为窗口内最新记录，不代表窗口内只有当天数据。
3. 用户选定项目或要求资格、截止和范围核验时，按需读取正文、有效更正及必要附件，核对模具用途、工艺及结构、采购类别、图纸和工件材料、数量及尺寸精度、适配压力机条件、试模与样件、交期、验收标准、模具寿命、维修备件、技术资料及知识产权和资格条件。仅在原文披露且适用时记录，不自行预设品牌、版本、数量、技术参数、标准或资质要求。已读正文确未披露才写“公告未披露”，未读或有疑点写“待核验”。不得仅凭标题认定资格、产品匹配或有效报名；行动前重新核验最新公告。
4. 用户明确要求下一页且前页有效并有可信 `hasNext=true` 时，沿用原日期、地域、关键词、类别、排序、页大小及过滤规则，仅请求下一页；以公告 ID 和发布时间与已知记录去重，报告原始、重复及新增条数，无前页标识说明去重缺口。末页、全页重复、错误页码、无效记录或业务失败时停止。页大小回显0不等于请求0，关键数据有效时允许主动单页续查，但不代表自动批量完整性已确认。
5. 统计或趋势分析未指定时间时按日历回溯近6个月（含当日；目标月无对应日取月末），优先使用适用且已核实的聚合接口，否则最多读取5页有限样本。说明实际日期、日期字段、页数、条数、筛选、去重单位、金额口径及截断限制；只称样本分析，不将公告数当项目数、样本占比当市场份额或混加预算、中标额与合同额。本次默认分析近6个月，不代表平台只有6个月历史，覆盖、权限及额度以实际为准。
6. 默认不自动全量翻页、逐条详情或批量附件。只读临时失败最多补试一次；鉴权、权限、额度、参数或业务异常停止并保留有效结果。用户明确全量或扩展时说明额度与限制，再依授权执行；不自动联系、投标、订阅或购买。失败说明原因、是否发出业务请求与下一步，不把失败当空结果；最多给1—2项贴合任务的下一步。

## 实际调用入口
随包 `scripts/query_bid.py` 使用 Python 3 标准库；字段与限制见 `references/bbiao-api-contract-v1.112.md`。从技能目录运行示例并按实际条件替换；`--dry-run` 不读密钥、不联网，真实查询需要联网、获授权凭据与额度。
```text
python scripts/query_bid.py query --keyword "冲压模具|冲压模|冲模|五金冲压模具" --classes 招标信息 --dry-run
python scripts/query_bid.py query --keyword "冲压模具|冲压模|冲模|五金冲压模具" --classes 招标信息
python scripts/query_bid.py analysis --keyword "冲压模具|冲压模|冲模|五金冲压模具" --classes 招标信息,中标信息 --max-pages 5
```
地区筛选字段含义以数据源为准；模具、冲压件、设备及维修须按公告分开判断。仅请求必要数据；按明确要求使用 `--page` 续页，按脚本帮助传入已知前页标识。需要详情时按实际返回的 ID 和发布时间调用 `detail`。运行环境不支持 Python 或平台不允许执行时说明限制，不冒称查询成功。

## API 概览
基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通方式与安全
先读取环境变量 `BBIAO_API_KEY`，从 `BBIAO_SERVER_URL` 读取服务地址，默认 [世舶科技 API 服务地址](https://gate.gov-bid.com)。缺密钥立即停止接口调用，访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 获取密钥（首次注册可免费获取300次调用），或安全提供已有密钥；可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。额度不足访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。

不自动注册、猜测密钥或显示真实密钥及完整请求地址；优先安全凭据库并同步用户级环境变量，不能设置时用权限受限的本地凭据文件，无法安全持久化要说明。脚本实际读取环境变量，平台使用凭据库或文件时须通过安全方式注入环境变量。不可将普通会话记忆当安全存储。自定义服务地址须确认可信且获授权。以公告原文及采购文件为准，记录来源和链接，不保证覆盖全部市场。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 试试这样问我
1. 查全国近30天冲压模具采购公告，先看第1页。
2. 查江苏冲压模具项目，区分模具制造、维修和冲压件采购。
3. 分析近6个月冲压模具采购公告的地区分布，说明样本范围和限制。
