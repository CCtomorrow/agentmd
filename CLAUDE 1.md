# 项目背景
OpenHarmony 项目采用API 11 进行开发，核心语言是 TypeScript (TS) 和 ArkTS (ETS)。

# 版本控制
使用svn做版本控制
- Status: `svn status`
- Diff: `svn diff`
- Commit: `svn commit -m "message"`
- Update: `svn update`
- Add file: `svn add <file>`
- Revert: `svn revert <file>`

# 构建指令
| Target | Command |
|--------|---------|
| Client HAP | `./hvigorw --mode module -p product=client_release -p module=app_pad_client@default -p buildMode=release assembleHap --parallel --incremental --daemon` |
| Server HAP | `./hvigorw --mode module -p product=server_release -p module=app_device_server@default -p buildMode=release assembleHap --parallel --incremental --daemon` |
| SDK HAR | `./hvigorw --mode module -p product=client_release -p module=grg_sdk@default -p buildMode=release assembleHar --parallel --incremental --daemon` |

# 清理
- Clean all: `./hvigorw clean --parallel --incremental --daemon`

# 工作规范
- 新工作计划创建新的plan文件，文件名根据任务名称命名。
- 请始终使用中文进行回复，包括生成的计划、说明、注释等各种文字内容。
- 所有注释用中文，变量函数用英文。
- 改动前先说明你打算改什么，确认后再动手。
- 新功能先写实现，不主动加测试，除非我明确要求。
- 修改完不用运行验证，除非我明确要求。
- 修改代码的时候，不要删除之前已经添加的注释。

# 禁止项
- 不要主动重构我没提到的文件。
- 不要删除任何文件，除非我明确说删掉。

# 压缩时保留
长对话被自动压缩时，按优先级保留：
1. 架构决策和它背后的理由
2. 改过哪些文件、改了什么
3. 当前进展状态
4. 还没做完的 TODO