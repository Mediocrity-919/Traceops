# TraceOps · 云服务故障调查回放

[打开演示](https://mediocrity-919.github.io/Traceops/) · [证据关系](https://mediocrity-919.github.io/Traceops/#evidence) · [发言纠错](https://mediocrity-919.github.io/Traceops/#review) · [系统架构](https://mediocrity-919.github.io/Traceops/#agents)

这是云计算课程的只读演示。若站点尚未启用，下载 `index.html` 后用浏览器打开即可。页面包含 8 场、64 轮封存实验的调度数据和脱敏解说。群聊文字按记录整理，页面不访问模型或实验服务器。

## 推荐体验顺序

1. 打开默认的 C03 动态组。第 2 轮后传入“CPU 均值达到 100%”的说法。第 3 轮的 P0 核验任务排在 P1 日志核查之前。
2. 切换固定轮询，同一传闻在第 6 轮才核实。这个差异反映了核验顺序，无法推出整场一定更快。
3. 打开证据关系，点击 M0055。14:03 的 60 秒均值为 34%，只能反驳同一时间桶的均值传闻。
4. 在发言纠错中区分均值与瞬时值，查看 F.2 轮询组第 10 轮到第 14 轮的更正。另一个练习检查连接池占用率的分母。
5. 切换 ECS 双故障，比较第 4 轮暂缓确认和第 5 轮补足证据。这里只展示受控实验的历史摘要。

## Agent 如何协作

```mermaid
flowchart TD
  start["事件与补充条件"] --> queue["待办问题队列"]
  queue --> scheduler["规则调度器"]
  scheduler --> metric["指标分析员"]
  scheduler --> change["变更审计员"]
  scheduler --> logs["日志分析员"]
  metric & change & logs --> verify["工具结果与校验"]
  verify --> ledger["证据账本"]
  ledger -->|证据缺口与失效判断| queue
  scheduler --> report["复盘撰写员"]
  ledger --> report
  report --> conclusion["带依据的结论与未决问题"]
  metric & change & logs --> speech["发言复核"]
  speech -->|F.2 原角色更正| queue
```

常规工作台使用 F.1 引擎与规则 v2 的发言复核。F.2 的主动更正和按信息价值调度是独立实验。页面单独标出历史版本及离线复判结果。选择轮次会重放当时的调度决定，没有实时执行新调查。

本仓库只提供静态网页与说明。无需安装依赖、登录服务、配置密钥或下载完整实验包。
