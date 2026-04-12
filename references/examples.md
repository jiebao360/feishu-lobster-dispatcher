# 使用示例

## 示例 0：任务完成后通知飞书工作助手

**场景**：收到龙虾的任务完成消息后，通知飞书工作助手生成汇总文档

**代码**：
```python
import json

# 收到龙虾完成消息后
completed_task = {
    "task_id": "TASK-20260406-004",
    "lobster_name": "通用内容创作虾",
    "deliverables": [
        "朋友圈文案 -20260406.md",
        "配图_3 张.png"
    ],
    "feishu_doc_link": "https://www.feishu.cn/docs/xxx",
    "feishu_drive_link": "https://www.feishu.cn/drive/xxx"
}

# 通知飞书工作助手
feishu_im_user_message(
    action="send",
    msg_type="text",
    receive_id_type="open_id",
    receive_id="ou_6dc3d9afdaf805b24b91ed21572cbd0e",  # 飞书工作助手
    content=json.dumps({
        "text": f"""📝 生成任务汇总文档通知

【任务批次】BATCH-20260406-001
【完成龙虾】{completed_task['lobster_name']}
【任务编号】{completed_task['task_id']}

【交付物清单】
- {chr(10).join(['- ' + d for d in completed_task['deliverables']])}

【飞书链接】
- 文档：{completed_task['feishu_doc_link']}
- 云盘：{completed_task['feishu_drive_link']}

---
请立即执行：
1. 生成任务汇总飞书文档
   - 标题：《2026-04-06 任务执行报告》
   - 包含：任务完成情况 + 交付物链接
   
2. 更新飞书多维表格
   - 表格：HxULbN8KTaIkCxsTmvYcg4ldnhh
   - 更新状态为 ✅已完成
   - 填入完成时间和产出链接
   
3. 归档交付物到飞书云盘
   - 创建文件夹：2026-04-06/任务交付
   - 上传所有文件

4. 通知宰相审核
   - 发送文档链接给宰相
   - 等待审核确认

📩 发送者：来合火"""
    })
)

print("✅ 已通知飞书工作助手生成文档")
```

**预期结果**：
- 飞书工作助手收到通知
- 创建飞书汇总文档
- 更新多维表格状态
- 归档文件到云盘

---

## 示例 1：通知单只龙虾

**场景**：让飞书工作助手整理今天的会议纪要

**代码**：
```python
import json

# 调用 feishu_im_user_message 工具
feishu_im_user_message(
    action="send",
    msg_type="text",
    receive_id_type="open_id",
    receive_id="ou_6dc3d9afdaf805b24b91ed21572cbd0e",  # 飞书工作助手
    content=json.dumps({
        "text": """🦞 任务分配通知

【任务编号】TASK-20260406-001
【任务名称】整理今天会议纪要
【期望产出】飞书文档《2026-04-06 会议纪要》
【截止时间】2026-04-06 18:00
【优先级】P1

【任务详情】
1. 查看今天上午的会议聊天记录
2. 提取关键决策和待办事项
3. 整理成结构化会议纪要
4. 保存到飞书知识库

【参考资料】
- 会议群聊：oc_xxx
- 纪要模板：飞书文档链接

---
请确认收到并回复：
1. 是否理解任务 ✅/❌
2. 预计完成时间
3. 是否需要协助

📩 发送者：来合火"""
    })
)
```

**预期结果**：
- 飞书工作助手收到私信
- 回复确认信息
- 开始执行任务

---

## 示例 2：批量通知 5 只龙虾

**场景**：通知所有龙虾准备开始今天的任务

**代码**：
```python
import json
import time

lobsters = [
    {"name": "飞书工作助手", "open_id": "ou_6dc3d9afdaf805b24b91ed21572cbd0e"},
    {"name": "电商 Seedance 导演虾", "open_id": "ou_515e27eb869b47ae795c4b9199a30df7"},
    {"name": "第二大脑笔记助手", "open_id": "ou_e8968865546f2e903379589dd830e3da"},
    {"name": "通用内容创作虾", "open_id": "ou_54229648a70a377e152420681ccb2689"},
    {"name": "图片素材生成虾", "open_id": "ou_7e15b696c9ebb1e54d1c1b8be8d23326"},
]

message = """🦞 工作通知

【通知类型】每日任务准备
【发送时间】2026-04-06 09:00

【今日重点】
1. 朋友圈文案创作（3 条）
2. 电商视频生成（2 条）
3. 知识库同步（1 次）

【统一要求】
- 保持在线状态
- 及时响应任务
- 遇到问题及时汇报

---
收到请回复"龙虾名称 + 在线待命"

📩 发送者：来合火"""

dispatch_results = []

for lobster in lobsters:
    try:
        result = feishu_im_user_message(
            action="send",
            msg_type="text",
            receive_id_type="open_id",
            receive_id=lobster["open_id"],
            content=json.dumps({"text": message})
        )
        
        dispatch_results.append({
            "name": lobster["name"],
            "status": "success",
            "result": result
        })
        
        # 避免发送过快，间隔 2 秒
        time.sleep(2)
        
    except Exception as e:
        dispatch_results.append({
            "name": lobster["name"],
            "status": "failed",
            "error": str(e)
        })

# 汇总结果
print(f"已通知 {len(dispatch_results)} 只龙虾")
print(f"成功：{sum(1 for r in dispatch_results if r['status'] == 'success')}")
print(f"失败：{sum(1 for r in dispatch_results if r['status'] == 'failed')}")
```

**预期结果**：
- 5 只龙虾全部收到消息
- 陆续回复"在线待命"
- 准备接收具体任务

---

## 示例 3：紧急任务通知

**场景**：临时需要紧急生成电商视频

**代码**：
```python
import json

feishu_im_user_message(
    action="send",
    msg_type="text",
    receive_id_type="open_id",
    receive_id="ou_515e27eb869b47ae795c4b9199a30df7",  # 电商 Seedance 导演虾
    content=json.dumps({
        "text": """🚨 紧急任务通知

【任务编号】TASK-20260406-005-URGENT
【任务名称】紧急生成护发精油电商视频
【截止时间】今天 15:00（3 小时后）
【优先级】🔴 P0

【任务详情】
客户临时要求今天下午展示视频，需要紧急制作

【视频要求】
- 时长：30 秒
- 风格：高端护肤
- 产品：护发精油
- 卖点：深层滋养、7 天见效

【参考资料】
- 产品图：/path/to/product.jpg
- 参考视频：/path/to/reference.mp4

---
⚠️ 此任务优先级最高，请立即处理！
收到请回复"收到，立即执行"

📩 发送者：来合火"""
    })
)
```

**预期结果**：
- 电商 Seedance 导演虾立即响应
- 暂停其他任务优先处理
- 按时交付视频

---

## 示例 4：任务进度追踪

**场景**：询问各龙虾任务进度

**代码**：
```python
import json

lobsters = [
    {"name": "通用内容创作虾", "open_id": "ou_54229648a70a377e152420681ccb2689"},
    {"name": "图片素材生成虾", "open_id": "ou_7e15b696c9ebb1e54d1c1b8be8d23326"},
]

message = """📊 任务进度询问

【任务编号】TASK-20260406-003
【任务名称】朋友圈文案 + 配图
【原定截止】今天 14:00
【当前时间】今天 13:30

【当前状态】
- 计划进度：100%
- 实际进度：待确认

---
请更新当前进度：
1. 已完成部分
2. 进行中部分
3. 遇到的困难
4. 是否需要协助

📩 发送者：来合火"""

for lobster in lobsters:
    feishu_im_user_message(
        action="send",
        msg_type="text",
        receive_id_type="open_id",
        receive_id=lobster["open_id"],
        content=json.dumps({"text": message})
    )
```

**预期结果**：
- 各龙虾回复当前进度
- 发现延迟及时调整
- 确保按时交付

---

## 最佳实践

1. **发送前检查**：
   - 确认飞书授权状态
   - 确认龙虾 open_id 正确
   - 确认消息内容完整

2. **发送中控制**：
   - 批量发送时增加间隔（2-5 秒）
   - 避免短时间发送大量消息
   - 记录每条消息的 message_id

3. **发送后追踪**：
   - 检查龙虾回复状态
   - 超时未回复发送提醒
   - 记录到任务日志

4. **错误处理**：
   - 发送失败重试 1 次
   - 仍失败则标记并报告
   - 不阻塞其他龙虾通知

5. **任务完成后**：
   - 收到完成消息立即通知飞书工作助手
   - 确保文档生成和表格更新
   - 形成完整闭环
