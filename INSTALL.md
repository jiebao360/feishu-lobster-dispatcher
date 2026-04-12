# Feishu Lobster Dispatcher - 技能安装指南

## 📦 快速安装

### 方式 1：从 GitHub 安装（推荐）

```bash
npx skills add jiebao360/feishu-lobster-dispatcher -g -y
```

### 方式 2：从 Clawhub 安装

```bash
clawhub install jiebao360/feishu-lobster-dispatcher
```

### 方式 3：本地安装

```bash
# 克隆技能仓库
git clone https://github.com/jiebao360/feishu-lobster-dispatcher.git ~/.openclaw/skills/feishu-lobster-dispatcher

# 或复制到指定工作区
cp -r ~/.openclaw/skills/feishu-lobster-dispatcher ~/.openclaw/workspace-main/agents/<你的龙虾>/skills/
```

---

## ✅ 验证安装

### 检查技能文件

```bash
ls -la ~/.openclaw/skills/feishu-lobster-dispatcher/
```

**应包含以下文件**：
- `SKILL.md` - 技能主文档
- `README.md` - 使用说明
- `package.json` - 技能配置
- `LICENSE` - 许可证
- `config/lobsters.json` - 龙虾配置
- `references/templates.md` - 消息模板
- `references/examples.md` - 使用示例

### 检查技能注册

```bash
# 查看已安装技能列表
openclaw skills list | grep lobster
```

---

## 🔧 配置说明

### 1. 龙虾配置（config/lobsters.json）

```json
{
  "lobsters": [
    {
      "name": "来合火的宰相",
      "open_id": "ou_bf50dd032cd352064ab2474e2aaacc0f",
      "role": "总协调、任务审核",
      "priority": 1
    },
    {
      "name": "飞书工作助手",
      "open_id": "ou_6dc3d9afdaf805b24b91ed21572cbd0e",
      "role": "飞书文档/日历/任务管理",
      "priority": 2
    }
    // ... 更多龙虾
  ],
  "sender": {
    "name": "来合火",
    "open_id": "ou_ea1d13b2c8850929aba7ecb626666eac"
  }
}
```

**自定义配置**：
- 添加新龙虾：在 `lobsters` 数组中添加新对象
- 修改 OpenID：根据实际情况更新 `open_id` 字段
- 调整优先级：修改 `priority` 数值（1=最高）

### 2. 飞书授权

**必需权限**：
- ✅ 飞书 IM 消息发送权限
- ✅ 用户身份 OAuth 授权

**授权步骤**：
1. 首次使用会弹出授权卡片
2. 点击卡片中的链接完成授权
3. 授权完成后重试操作

---

## 🚀 使用示例

### 示例 1：通知单只龙虾

```python
import json

# 在你的龙虾技能中调用
feishu_im_user_message(
    action="send",
    msg_type="text",
    receive_id_type="open_id",
    receive_id="ou_6dc3d9afdaf805b24b91ed21572cbd0e",  # 目标龙虾
    content=json.dumps({
        "text": """🦞 任务分配通知

【任务编号】TASK-20260406-001
【任务名称】整理会议纪要
【截止时间】2026-04-06 18:00

【任务详情】
...

📩 发送者：来合火"""
    })
)
```

### 示例 2：批量通知

```python
import json
import time

# 读取龙虾配置
with open('~/.openclaw/skills/feishu-lobster-dispatcher/config/lobsters.json') as f:
    config = json.load(f)

lobsters = config['lobsters']
message = "🦞 工作通知\n\n【通知类型】每日任务准备\n..."

for lobster in lobsters:
    feishu_im_user_message(
        action="send",
        msg_type="text",
        receive_id_type="open_id",
        receive_id=lobster['open_id'],
        content=json.dumps({"text": message})
    )
    time.sleep(2)  # 避免发送过快
```

### 示例 3：使用模板

```python
# 读取模板
with open('~/.openclaw/skills/feishu-lobster-dispatcher/references/templates.md') as f:
    templates = f.read()

# 替换模板变量
message = templates.replace('{日期}', '20260406')
                         .replace('{序号}', '001')
                         .replace('{任务名称}', '你的任务')
                         # ... 更多替换

# 发送消息
feishu_im_user_message(
    action="send",
    msg_type="text",
    receive_id_type="open_id",
    receive_id=target_open_id,
    content=json.dumps({"text": message})
)
```

---

## 📋 消息模板

### 标准任务分配

```
🦞 任务分配通知

【任务编号】TASK-{日期}-{序号}
【任务名称】{任务名称}
【期望产出】{交付物}
【截止时间】{截止时间}
【优先级】{P0/P1/P2}

【任务详情】
{详细描述}

【参考资料】
{链接/文件}

---
请确认收到并回复：
1. 是否理解任务 ✅/❌
2. 预计完成时间
3. 是否需要协助

📩 发送者：来合火
```

### 紧急任务

```
🚨 紧急任务通知

【任务编号】TASK-{日期}-{序号}-URGENT
【任务名称】{任务名称}
【截止时间】{紧急时间}
【优先级】🔴 P0

【任务详情】
{详细描述}

【交付要求】
{具体要求}

---
⚠️ 此任务优先级最高，请立即处理！
收到请回复"收到，立即执行"

📩 发送者：来合火
```

---

## ⚠️ 常见问题

### Q1: 提示需要飞书授权

**A**: 首次使用需要完成飞书 OAuth 授权
- 系统会弹出授权卡片
- 点击卡片中的链接完成授权
- 授权完成后重试操作

### Q2: 发送消息失败

**A**: 检查以下几点：
1. 飞书授权是否完成
2. OpenID 是否正确
3. 消息内容是否超过 3000 字符
4. 是否短时间内发送过多消息

### Q3: 如何添加新龙虾

**A**: 编辑 `config/lobsters.json`：
```json
{
  "lobsters": [
    {
      "name": "新龙虾名称",
      "open_id": "ou_xxx",
      "role": "职责描述",
      "priority": 2
    }
  ]
}
```

### Q4: 技能同步到多个工作区

**A**: 使用复制命令：
```bash
# 同步到所有工作区
for agent_dir in ~/.openclaw/workspace-main/agents/*/; do
  skills_dir="${agent_dir}skills"
  mkdir -p "$skills_dir"
  cp -r ~/.openclaw/skills/feishu-lobster-dispatcher "$skills_dir/"
  echo "✅ 同步到：$agent_dir"
done
```

---

## 📊 最佳实践

1. **发送前检查**
   - 确认飞书授权状态
   - 确认目标龙虾 OpenID 正确
   - 确认消息内容完整

2. **发送中控制**
   - 批量发送时增加间隔（2-5 秒）
   - 避免短时间发送大量消息
   - 记录每条消息的 message_id

3. **发送后追踪**
   - 检查龙虾回复状态
   - 超时未回复发送提醒
   - 记录到任务日志

4. **错误处理**
   - 发送失败重试 1 次
   - 仍失败则标记并报告
   - 不阻塞其他龙虾通知

---

## 🔗 相关资源

- **GitHub 仓库**: https://github.com/jiebao360/feishu-lobster-dispatcher
- **技能文档**: `~/.openclaw/skills/feishu-lobster-dispatcher/SKILL.md`
- **使用示例**: `~/.openclaw/skills/feishu-lobster-dispatcher/references/examples.md`
- **消息模板**: `~/.openclaw/skills/feishu-lobster-dispatcher/references/templates.md`

---

## 📝 更新日志

### v1.0.0 (2026-04-06)
- ✅ 初始版本发布
- ✅ 支持飞书用户身份发送消息
- ✅ 支持批量通知多只龙虾
- ✅ 提供标准化消息模板
- ✅ 支持发送状态追踪
- ✅ 同步到 23 个龙虾工作区

---

*创建时间：2026-04-06*  
*维护人：主龙虾（总指挥）*  
*技能作者：来合火*
