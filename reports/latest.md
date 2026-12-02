# 采集报告

- 采集时间：2026-12-02T09:31:38+08:00（北京时间）
- 成功率：9/11（81.8%）
- 在招岗位：1226 条；覆盖事务所：11 家；今日新增：3

## 各数据源

| 事务所 | 状态 | 条数 | 耗时(s) | 说明 |
| --- | --- | --- | --- | --- |
| 立信 | 成功 | 181 | 2.8 | - |
| 大华 | 成功 | 66 | 3.9 | - |
| 大信 | 成功 | 52 | 2.0 | - |
| 安永 | 失败 | 0 | 9.7 | RuntimeError: HTTPSConnectionPool(host='careers.ey.com', port=443): Max retries exceeded with url: /ey/search/?q=&locationsearch=China&startrow=0 (Caused by SSLError(SSLCertVerificationError(1, '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: certificate has expired (_ssl.c:1011)'))) |
| 致同 | 成功 | 88 | 1.8 | - |
| 容诚 | 失败 | 0 | 159.9 | RuntimeError: HTTPSConnectionPool(host='careers.rccpa.com.cn', port=443): Max retries exceeded with url: /eRecruit/recruit/position/getIndexPositions?type=2&titleSite= (Caused by ConnectTimeoutError(<HTTPSConnection(host='careers.rccpa.com.cn', port=443) at 0x71aa82445610>, 'Connection to careers.rccpa.com.cn timed out. (connect timeout=25)')) |
| 信永中和 | 成功 | 220 | 107.6 | - |
| 天健 | 成功 | 93 | 3.6 | - |
| 天职国际 | 成功 | 321 | 6.2 | - |
| 中汇 | 成功 | 78 | 1.8 | - |
| 中审众环 | 成功 | 22 | 1.6 | - |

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
