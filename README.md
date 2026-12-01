# DataPilot · 智能数据分析平台

DataPilot 面向需要快速看懂 CSV 或 Excel 表格的人。上传数据后，可以在工作台查看字段和缺失值、计算指标、绘制图表，也可以带着这份数据进入对话，用自然语言提问。

![DataPilot 首页](docs/datapilot/home.jpg)

## 能做什么

| 场景 | 可以完成的分析 |
| --- | --- |
| 通用表格分析 | 查看数值统计和缺失值，按选定字段分组汇总并生成柱状图或折线图。适用于遥测、实验和运营数据。 |
| 销售经营分析 | 映射日期、销售额、成本和分组字段，计算月度趋势、销售增长率以及区域或商品的变化贡献。 |
| 自然语言问数 | 在对话中查询已绑定的数据集，查看数据结构、筛选结果、统计明细和图表。 |

没有文件时，可以点击「导入演示数据」，比较 2026 年 10 月和 9 月的销售变化。工作台会展示各区域的贡献和底层数值，方便核对结果。手动计算无需调用模型。[经营分析示例](docs/datapilot/business-analysis.md)

## 我的实现

我基于 DeerFlow 的公共扩展接口实现了 DataPilot。DeerFlow 提供账号登录、会话管理和 Agent 运行框架，数据集、分析工具和图表是我扩展的部分。

- **数据接入与隔离** — 支持 UTF-8 CSV 和 XLSX，上传工作簿时可选择工作表。数据保存在 SQLite，按服务端识别的账号隔离。每个分析会话固定绑定一个数据集。
- **五个数据工具** — 提供数据集清单、字段画像、受控查询、经营分析和图表生成。模型传入字段、筛选条件与聚合方式，后端校验后构造参数化查询。
- **统计与图表** — 工作台和 Agent 共用同一套计算逻辑。后端返回结构化数值、来源与计算口径，前端通过 Zod 校验后用 React 渲染图表。

**技术栈** Python、FastAPI、SQLite、DeerFlow 扩展 API、Next.js、React、TypeScript、Zod。

## 本地运行

准备 Python 3.12+、Node.js 22+、pnpm、uv、nginx 和 GNU Make。在 Windows 使用具备这些工具的 Git Bash。环境配置见 [DeerFlow 安装说明](https://github.com/bytedance/deer-flow/blob/1dd6d056278536af1cb4fc60347f4ca40fcb629b/README.md#quick-start)。

```bash
git clone --branch datapilot https://github.com/zyh141665/datapilot.git
cd datapilot
make check
make install
make setup
uv run --project backend python scripts/datapilot_setup.py
make dev
```

打开 [DataPilot 工作台](http://localhost:2026/workspace/data)。首次启动时按页面提示创建管理员账号，随后登录并导入数据。

## 验证与范围

2026 年 11 月 4 日的回归记录包括 **83 项 Python 测试**和 **95 项前端测试**通过。当前支持单表描述性分析，上传限额为 5 MiB、10,000 行和 50 列，经营分析最多覆盖 24 个月。[扩展实现与完整限制](examples/datapilot-analysis/README.md)

默认通过本机回环地址提供服务。上游安装、部署与组件文档见 [DeerFlow 仓库](https://github.com/bytedance/deer-flow)。本仓库保留上游 [MIT 许可证](LICENSE) 及署名。
