# Moushi Skill V2.0（含本地控制台）

本 ZIP 已将 Skill、参考规范、模板、Schema、独立 HTML 控制台和共享数据文件合并。解压后将整个 `moushi/` 目录作为 Skill 工程保留；在支持的 Agent 环境中安装该目录并确保运行时有权写入 `moushi-data.json`。

## 启动控制台
运行 `START-CONSOLE.command`（需 Python 3），浏览器打开 `http://localhost:8765/console/`。也可在本目录运行 `python3 -m http.server 8765`。不要用 `file://` 打开 HTML：浏览器会阻止读取共享 JSON。

## 自动归档模式
Agent 在实际执行 Skill 且拥有目录文件写入工具时，将决策、任务状态、风险和复盘写入根目录 `moushi-data.json`；页面打开和手动刷新时读取该文件。首次打开会初始化空 JSON。Agent 无法访问该目录时必须提示，不能假称自动记录。页面编辑仍为浏览器 localStorage，不能回写共享文件；此为单向自动归档。

## 边界
当前为单 Agent 内部职能。HTML 不调用模型、不在后台执行、不与 Skill 自动双向同步。若将 Skill 安装到其他目录，需让 Agent 归档文件路径指向同一份 `moushi-data.json`，并让本地 HTTP 服务以该目录为根。
