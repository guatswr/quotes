# Quotes Backup

桂航绯想天语录插件的数据备份仓库，用于保存语录数据库、图片及相关资源。

## 数据结构

```text
quotes/
├── quotes.sqlite3              # 当前语录数据库
├── quotes.json.bak             # 旧版 JSON 数据备份
├── groups/
│   └── {session_key}/
│       ├── images/             # 当前会话的语录与图库图片
│       ├── media/              # 聊天记录中的媒体文件
│       └── cache/              # 可重新生成的渲染缓存
├── images/                     # 旧版或兼容图片目录
└── cache/                      # 旧版或全局缓存目录
```

`quotes.sqlite3` 是主要数据源，包含：

- 语录文本及发送者信息
- 标签绑定
- 随机图库索引
- 图片和媒体资源引用
- 防连续重复状态
- 已发送语录索引

请勿在 AstrBot 运行期间手动编辑数据库。

## 自动备份

本仓库由 AstrBot Quotes 插件定期执行：

```bash
git add .
git commit -m "chore: automatic quotes backup ({timestamp})"
git push
```

Bot 管理员也可以发送以下指令立即触发：

```text
/语录备份
```

没有数据变更时不会创建空提交；提交成功但推送失败时，下一次备份会继续尝试推送。

## 恢复数据

1. 停止 AstrBot，避免恢复过程中继续写入数据库。
2. 备份当前的 `data/plugin_data/quotes/`。
3. 将本仓库完整恢复到：

   ```text
   data/plugin_data/quotes/
   ```

4. 确保 AstrBot 运行用户拥有目录读写权限。
5. 重新启动 AstrBot，并执行：

   ```text
   /语录存储检查
   ```

恢复时应同时保留数据库和图片资源，不能只恢复 `quotes.sqlite3`。

## Docker 路径

标准 Docker Compose 部署中：

```text
容器内：/AstrBot/data/plugin_data/quotes
宿主机：<AstrBot 部署目录>/data/plugin_data/quotes
```

如果 Git 报告 `dubious ownership`，需要在容器运行用户下信任该目录：

```bash
git config --global --add safe.directory /AstrBot/data/plugin_data/quotes
```

## 建议忽略的文件

以下文件可重新生成或属于 SQLite 临时文件：

```gitignore
cache/
groups/*/cache/
*.sqlite3-wal
*.sqlite3-shm
```

注意：`.gitignore` 只影响尚未跟踪的文件，不会自动删除已经进入 Git 历史的数据。

## Related Project

- [AstrBot Quotes Plugin](https://github.com/guatswr/astrbot_quotes_plugin)
