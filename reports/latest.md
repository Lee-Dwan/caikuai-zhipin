# 采集报告

- 采集时间：2026-12-26T11:45:39+08:00（北京时间）
- 成功率：8/11（72.7%）
- 在招岗位：1218 条；覆盖事务所：11 家；今日新增：0

## 各数据源

| 事务所 | 状态 | 条数 | 耗时(s) | 说明 |
| --- | --- | --- | --- | --- |
| 立信 | 成功 | 169 | 2.1 | - |
| 大华 | 成功 | 66 | 1.2 | - |
| 大信 | 成功 | 53 | 1.7 | - |
| 安永 | 成功 | 80 | 70.6 | - |
| 致同 | 成功 | 83 | 2.0 | - |
| 容诚 | 失败 | 0 | 43.4 | RuntimeError: HTTPSConnectionPool(host='careers.rccpa.com.cn', port=443): Max retries exceeded with url: /eRecruit/recruit/position/getIndexPositions?type=2&titleSite= (Caused by NameResolutionError("HTTPSConnection(host='careers.rccpa.com.cn', port=443): Failed to resolve 'careers.rccpa.com.cn' ([Errno -3] Temporary failure in name resolution)")) |
| 信永中和 | 失败 | 0 | 10.5 | RuntimeError: ('Connection aborted.', RemoteDisconnected('Remote end closed connection without response')) |
| 天健 | 成功 | 93 | 1.8 | - |
| 天职国际 | 成功 | 323 | 4.6 | - |
| 中汇 | 成功 | 77 | 1.5 | - |
| 中审众环 | 失败 | 0 | 9.2 | RuntimeError: HTTPSConnectionPool(host='job.zszhcpa.cn', port=443): Max retries exceeded with url: /api/Jobad/GetJobAdPageList (Caused by NewConnectionError("HTTPSConnection(host='job.zszhcpa.cn', port=443): Failed to establish a new connection: [Errno 111] Connection refused")) |

## 未纳入自动采集

- **天衡**：官网 join-us 栏目仅有校园招聘信息，暂无公开社招岗位
- **德勤**：官方招聘门户为 SuccessFactors/wecruit，需登录交互，未开放公开岗位列表接口
- **普华永道**：官网(Workday)存在频率限制，CX 接口持续返回 429，无法稳定自动采集；仅保留官网入口
- **毕马威**：官网招聘页无岗位列表与公开接口（job-search 页面 404）
- **苏亚金诚**：官网仅有招聘简介与邮箱投递方式，无结构化岗位列表

## 数据口径

- 仅收录社会招聘，校招/实习岗位在采集阶段即被排除；
- 岗位连续 2 次采集成功且官网未再出现才判定下架；采集失败时保留历史数据并标记异常；
- 投递链接均指向事务所官方页面。
