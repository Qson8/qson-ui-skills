# qson-ui-calendar - 日历格子标签

## 使用

- Invoke this skill when the user wants 日历格子标签 effects, mentions qson_ui_calendar, or asks for 日历、农历、吉日、日历标签、打卡日历.

- This is a standalone skill in the qson-ui-skills family. The family index is the `qson_ui` skill, which lists all sibling qson_ui_ prefixed skills.

- Read [the calendar patterns reference](references/calendar-patterns.md) before writing code.

- Keep any timing or size the source video did not verify labelled as a recommended value.

# 日历类 - 日历格子标签 Calendar Cell Labels

分类：calendar / 日历、农历、吉日、打卡
关键词：日历、农历、吉日、日历标签、打卡日历、冥想打卡、事件标签、周数
状态：draft（新开，2026-12-11，Yet 参考＋KoiDay 3.13＋一念禅打卡日历，无 demo）
来源：KoiDay 3.13 日历吉日标签（2026-12-11 Yet 落地评估）＋一念禅打卡日历＋Yet 倒数日 App 日历视图（2026-12-11 主聊拆解 9 张宣传图）。日历是独立界面类型，塞进 components 会撑破分类，故新开。

## 5 个模式

- LUNAR-WEEK-GRID 农历＋周数：格子里公历日期为主，农历日期为副，周数标在行首。农历只写到“初十／廿／三十”这一级，不写完整干支。
- LUCKY-RED-DOT 吉日朱红点：日子是吉日（KoiScore 达标或宜事项匹配）就在格子里打一个朱红点。朱红只点睛，一天一个点，不许满格飘红。
- EVENT-SHORT-LABEL 事件短标签：那天家里有安排就标事项名，2–4 字灰字（如“婚”“搬”“宜”）。标签是信息，不是装饰。
- ONE-DOT-ONE-LABEL 一天最多 1 点＋1 标签：多了折叠成“＋N”，不许把格子堆满。点进格子进日期详情看全部。
- CHECKIN-DAY-MARK 打卡日标记：冥想／打卡过的日子在格子里留一个已打卡标记（填色圆点或小勾），连续打卡的日子连成一条线。断档当天不补标，不许造假。

## 通用规则

- 一格四类信息封顶：公历、农历、吉日点、事件标签（打卡标记与事件标签不同时出现时可互换位置）。超过四类就进详情页，不许塞进格子。
- 吉日点与事件标签不抢色：朱红只给吉日，事件标签只用灰字；一格里红色只能出现一次。
- 性能：不要现算一整年的 KoiScore，只预计算当前可见月（前后各多算一个月做缓存），滑月时再算。
