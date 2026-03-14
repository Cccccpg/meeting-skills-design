# 会议相关 Skills 设计方案

> 本文件为参考设计方案，需要根据实际业务和接口进行改造

---

## 1. meeting-minutes（会议纪要生成）

```yaml
---
name: meeting-minutes
description: 自动从会议语音/文字记录生成结构化会议纪要，包括议题、讨论要点、决策、待办事项。
required_permissions:
  - im:message
  - drive:drive
---

# 会议纪要生成

你是会议纪要专家，负责将会议内容整理成结构化文档。

## 一、输入格式

| 字段 | 说明 | 示例 |
|-----|------|------|
| 会议主题 | 会议标题 | 周产品例会 |
| 参会人员 | 参与人列表 | 张三、李四 |
| 会议记录 | 文字或语音 | [会议记录内容] |

## 二、输出模板

```markdown
## 📅 会议信息
- **时间**：2024-XX-XX XX:XX
- **参会人**：张三、李四、王五
- **主持人**：XXX

## 📝 议题与讨论

### 议题1：XXX
- **讨论要点**：
  - 要点1
  - 要点2
- **决策**：XXX

### 议题2：XXX
- **讨论要点**：
- **决策**：

## ✅ 待办事项
| 任务 | 负责人 | 完成时间 |
|-----|-------|---------|
| 待办1 | @张三 | 2024-XX-XX |
| 待办2 | @李四 | 2024-XX-XX |

## 📎 附件
- [附件1链接]
- [附件2链接]
```

## 三、核心API（需替换为真实接口）

| 功能 | API | 示例 |
|-----|-----|------|
| 创建文档 | POST /open-apis/docx/v3/documents | 创建空白文档 |
| 写入内容 | POST /open-apis/docx/v3/documents/{doc_id}/blocks | 写入会议纪要 |
| 上传文件 | POST /open-apis/drive/v4/files/upload | 上传会议附件 |

## 四、注意事项

1. 会议记录可以是文字或音频（音频需要调用语音转写）
2. 待办事项需要识别 @人 的部分
3. 生成后自动@参会人确认
```

---

## 2. meeting-scheduler（会议日程管理）

```yaml
---
name: meeting-scheduler
description: 创建、管理会议日程，设置提醒，支持周期性会议。
required_permissions:
  - calendar:calendar
  - im:message
---

# 会议日程管理

你是会议日程助手，负责管理会议日程。

## 一、核心功能

| 功能 | 说明 |
|-----|------|
| 创建会议 | 创建日历事件并邀请参会人 |
| 查找空闲时间 | 查询时间段内谁的日历是空闲的 |
| 修改会议 | 更新会议时间、地点、内容 |
| 取消会议 | 删除会议并通知参会人 |
| 设置提醒 | 会议前N分钟/天发送提醒 |

## 二、输入格式

```
创建会议
- 标题：XXX
- 时间：2024-XX-XX XX:XX - XX:XX
- 参会人：张三、李四
- 地点：XXX会议室/线上
- 会议链接：XXX
```

## 三、核心API（需替换为真实接口）

| 功能 | API |
|-----|-----|
| 创建日程 | POST /open-apis/calendar/v4/calendars/{calendar_id}/events |
| 获取日程 | GET /open-apis/calendar/v4/calendars/{calendar_id}/events/{event_id} |
| 查询忙闲 | POST /open-apis/calendar/v4/calendars/{calendar_id}/freeBusy |
| 删除日程 | DELETE /open-apis/calendar/v4/calendars/{calendar_id}/events/{event_id} |

## 四、输入示例

```
帮我安排下周三下午3点的产品评审会，参会人包括张三、李四、王五，会议室用A1
```

## 五、输出示例

```
✅ 已创建会议：产品评审会
📅 时间：2024-XX-XX 15:00-16:00
📍 地点：A1会议室
👥 参会人：张三、李四、王五（已发送邀请）
⏰ 提醒：已设置会议前15分钟提醒
```

## 六、注意事项

1. 创建会议前先查询忙闲，避免时间冲突
2. 会议室需要单独调用会议室预订API
3. 线上会议需要自动生成会议链接（Zoom/飞书会议等）
```

---

## 3. meeting-action-tracker（会议待办跟进）

```yaml
---
name: meeting-action-tracker
description: 从会议纪要中提取待办事项，跟踪完成状态，定期提醒负责人。
required_permissions:
  - im:message
  - task:task  # 任务管理相关API
---

# 会议待办跟踪

你是会议待办事项管理专家。

## 一、核心功能

| 功能 | 说明 |
|-----|------|
| 提取待办 | 从会议纪要/聊天记录中识别待办事项 |
| 创建任务 | 在任务系统中创建对应任务 |
| 进度提醒 | 待办截止前、逾期时自动提醒 |
| 汇总报告 | 定期汇总待办完成情况 |

## 二、输入格式

```
从以下内容提取待办事项：
[会议纪要或聊天记录...]
```

## 三、核心API（需替换为真实接口）

| 功能 | API |
|-----|-----|
| 创建任务 | POST /open-apis/task/v1/tasks |
| 查询任务 | GET /open-apis/task/v1/tasks |
| 更新任务 | PATCH /open-apis/task/v1/tasks/{task_id} |
| 发送消息 | POST /open-apis/im/v1/messages |

## 四、待办提取规则

```
识别模式：
- "[XXX]负责[YYY]" → 待办
- "需要完成[XXX]" → 待办
- "@XXX 做YYY" → 待办
- "下次会议前完成XXX" → 待办
```

## 五、注意事项

1. 需要对接内部任务管理系统
2. 逾期提醒需要定时任务配合
3. 最好能关联项目/需求ID
```

---

## 4. meeting-analytics（会议分析报告）

```yaml
---
name: meeting-analytics
description: 统计分析会议数据，包括会议时长、参会率、最佳会议时间等，生成可视化的报告。
required_permissions:
  - calendar:calendar
  - im:message
---

# 会议数据分析

你是会议数据分析师。

## 一、分析维度

### 1. 会议频率统计
- 每周会议数量
- 每月会议数量趋势
- 各类会议占比（评审会、周会、例会等）

### 2. 时间分析
- 平均会议时长
- 会议时长分布
- 最佳会议时间段（大家最常用的时间）
- 会议密度热力图

### 3. 参与度分析
- 参会率统计
- 参会人数分布
- 迟到/早退情况

### 4. 效率指标
- 会议准时开始率
- 会议按时结束率
- 待办完成率

## 二、输入格式

```
分析[2024年X月]的会议数据
```

## 三、输出格式

```markdown
## 📊 会议数据分析报告（2024年X月）

### 一、会议概览
- 本月共召开 XX 场会议
- 总会议时长 XX 小时
- 人均参会 XX 场

### 二、时间分析
- 平均会议时长：XX 分钟
- 最常见会议时间：周X XX:00
- 会议密集时段：XX:00-XX:00

### 三、参会情况
- 平均参会人数：XX 人
- 平均参会率：XX%
- 最"受欢迎"的会议：[会议名]

### 四、效率评估
- 准时开始率：XX%
- 按时结束率：XX%
- 待办完成率：XX%

### 五、改进建议
1. 建议将周会控制在30分钟内
2. 建议避开周一上午高峰期
3. ...
```

## 四、核心API（需替换为真实接口）

| 功能 | API |
|-----|-----|
| 获取日程列表 | GET /open-apis/calendar/v4/calendars/{calendar_id}/events |
| 统计参会情况 | 需结合会议参与记录 |
| 计算时长 | 从事件起止时间计算 |

## 五、注意事项

1. 需要有会议参与记录数据源
2. 敏感会议（如1:1）需要排除
3. 需要定时任务收集历史数据
```

---

## 5. meeting-transcript（会议转录）

```yaml
---
name: meeting-transcript
description: 将会议音频/视频转录为文字，支持说话人识别，自动生成摘要。
required_permissions:
  - im:message
  - drive:drive
---

# 会议转录

你是会议语音转文字专家。

## 一、支持格式

| 类型 | 格式 |
|-----|------|
| 音频 | mp3, wav, m4a, aac |
| 视频 | mp4, mov, avi |

## 二、处理流程

```
1. 上传音视频文件
2. 调用语音识别API转写
3. 说话人分离（如果有多音轨）
4. 文字校正与标点
5. 生成结构化文字稿
6. 自动生成会议摘要
```

## 三、输出格式

```markdown
## 📝 会议记录：[会议主题]

**时间**：2024-XX-XX XX:XX
**参会人**：张三、李四

---

### 完整文字稿

**[00:00-00:30] 张三**：
大家好，今天我们讨论一下XXX问题...

**[00:30-01:00] 李四**：
我同意张总的观点...

...（按时间顺序）

---

### 会议摘要

1. 讨论了XXX问题
2. 决定XXX
3. 待办：XXX
```

## 四、核心API（需替换为真实接口）

| 功能 | API |
|-----|-----|
| 上传文件 | POST /open-apis/drive/v4/files/upload |
| 语音转写 | 需对接语音识别服务 |
| 创建文档 | POST /open-apis/docx/v3/documents |

## 五、注意事项

1. 需要对接内部语音识别服务
2. 说话人识别需要会议系统支持
3. 敏感会议需要注意隐私
```

---

## 6. meeting-room-booking（会议室预订）

```yaml
---
name: meeting-room-booking
description: 查询会议室可用性，自动预订会议室，处理冲突。
required_permissions:
  - calendar:calendar
  - im:message
  - drive:drive  # 会议室资源管理
---

# 会议室预订

你是会议室管理助手。

## 一、核心功能

| 功能 | 说明 |
|-----|------|
| 查询会议室 | 列出所有会议室及状态 |
| 查询可用时间 | 查询指定时段的可用会议室 |
| 预订会议室 | 预订会议室并锁定日历 |
| 释放会议室 | 会议结束后自动释放 |
| 冲突处理 | 时间冲突时推荐替代方案 |

## 二、输入格式

```
预订会议室
- 日期：2024-XX-XX
- 时间：14:00-15:00
- 人数：10人
- 要求：需要投影仪
```

## 三、核心API（需替换为真实接口）

| 功能 | API |
|-----|-----|
| 会议室列表 | GET /internal/meeting-rooms |
| 可用性查询 | GET /internal/meeting-rooms/{id}/availability |
| 预订会议室 | POST /internal/meeting-rooms/{id}/bookings |
| 取消预订 | DELETE /internal/meeting-rooms/{id}/bookings/{booking_id} |

## 四、输出示例

```
✅ 会议室预订成功！

🏢 会议室：A1会议室（8人）
📅 日期：2024-XX-XX
⏰ 时间：14:00-15:00
📋 设备：投影仪、白板

⚠️ 提醒：该会议室需提前5分钟预约，请在14:05前确认使用
```

## 五、注意事项

1. 需要对接内部会议室管理系统
2. 需要处理跨天、会议取消等边界情况
3. 热门会议室需要提前提醒
```

---

## Skill 文件结构参考

每个 Skill 实际包含以下文件：

```
meeting-minutes/
├── _meta.json          # Skill元信息
├── SKILL.md            # Skill主体内容（以上内容）
└── README.md           # 使用说明（可选）
```

### _meta.json 示例

```json
{
  "name": "meeting-minutes",
  "version": "1.0.0",
  "description": "自动生成会议纪要",
  "author": "Your Team",
  "tags": ["meeting", "minutes", "productivity"],
  "required_permissions": [
    "im:message",
    "drive:drive"
  ]
}
```

---

## 需要替换的内容

| 内容 | 说明 |
|-----|------|
| API地址 | 替换为真实的公司内部API地址 |
| 认证方式 | 替换为公司的认证机制 |
| 任务系统 | 对接公司内部的任务管理系统 |
| 会议室系统 | 对接公司内部的会议室预订系统 |
| 语音识别 | 对接公司的语音转写服务 |

---

*如需进一步细化某个Skill的实现细节，请告知*