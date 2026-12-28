# 微信读书年度数据与接口参考

执行年度总结前先读此文件，并在实际调用前核实适用于当时安装版本的技能说明和接口参数。

## 凭证

- 仅从运行环境的 `WEREAD_API_KEY` 或用户授权的安全密钥连接获取凭证。
- 缺失时告知用户需要先安全连接微信读书账号；绝不要让用户把 API key 贴到聊天、HTML、日志、脚本或 URL 中。
- 不硬编码密钥、不把密钥写入子进程参数；响应和日志不能包含 authorization header。

## Gateway 请求

当前接口文档中的入口：`POST https://i.weread.qq.com/api/agent/gateway`，头部 `Authorization: Bearer <secret>`，JSON 请求必须在顶层包含 `api_name` 与当前说明规定的 `skill_version`；业务参数平铺在顶层。调用前核对实际已安装技能版本，不要假设版本永久固定。

年度统计请求示例（仅按匹配版本文档核验后使用）：

```json
{"api_name":"/readdata/detail","mode":"annually","baseTime":1767225600,"skill_version":"当前技能文档版本"}
```

`baseTime` 必须在目标年份内；服务器按自然年归一。跨年范围需每年分别查，再按实际周期组合。

## 年度回包口径

- `totalReadTime`：请求周期阅读/收听总时长，单位秒；作为年度合计主值。
- `readDays`：有效阅读天数（按有效阅读规则，如单日满一分钟）；不要把它与所有存在记录日混为一谈。
- `dayAverageReadTime`：按自然日计算的日均秒数，不是按阅读日平均。
- `compare`：与上一周期日均时长的比例，仅在回包提供时展示；如为负值表示下降。
- `readTimes`：时间桶明细，值为秒；可以用于逐月展示，不以其替代 `totalReadTime` 主值。
- `dailyReadTimes`：可能是日期级秒数，可用于日历或精确边界分析；不得把它误认作单月桶。
- `shareInfo.hadReadingCount`：年度读过内容数量；`finishReadingCount` 是年度读完内容数量；不要混用。
- `shareInfo.hadReadingBookIds` 是非专辑“读过”列表；`finishReadingBookIds` 是非专辑“读完”列表。封面墙只使用后者，并以其 ID 数核对封面数。
- `shareInfo.notesCount`：年度笔记条数。
- `readLongest[]`：当前周期阅读时间排行，最多 10 条；条目可能有 `book` 或 `albumInfo`，`readTime` 为秒。必须使用对应条目来源类型。
- `preferCategory[]`：分类展示名、阅读秒数和阅读本数等；偏好权重 `val` 是相对权重，不是阅读时间或占比百分数。
- `preferAuthor[]`：作者数与阅读时长可能返回格式化字符串，不要再将其当作秒。

所有展示时长统一把秒换成小时/分钟，并注明年统计截止日（年度未完结时）。所有时间戳用用户时区格式化。

## 书籍封面和书名

只对最终已确认的年度已读完 ID 调 `/book/info`，请求字段 `bookId`（字符串）。核对返回 `bookId` 与请求 ID 完全一致，防止并发批处理串行错配；按该 ID 保存标题、作者、`cover`、可用的 `readerLink`/`deepLink`。封面只能从该书回包所提供的 `cover` 下载，不用标题搜索或猜链接替代。若获取失败必须记录失败 ID，不可用书架封面或另一书封面补位。

书的跳转链接优先 `readerLink`，没有则 `deepLink`，两者皆无则不构造链接。页面展示书名、作者时以回包字段为准。

## 内容计算检查

- 月柱按年度 `readTimes` 的时间戳桶日期和用户时区换算月份；检查 12 个桶与实际返回数据一致。
- 若使用“分类阅读最多”“分类读得最久”等词，分别以 `readingCount` 与 `readingTime` 独立排序，不要混为一项。
- 关键词是编辑性归纳：每个主题要能指向阅读天数、书目、分类、笔记、总时长等事实；没有数据依据的性格推断应避免。
- 接口出错、部分字段缺失或封面下载失败时，不创造数值；注明省略的项目及数量。
