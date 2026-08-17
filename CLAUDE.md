# DeepSeek Harness 个人开发规范

基于 deepseek-ai/deepseek-harness 二次开发的插件化 AI Agent 运行框架：TypeScript / Node.js 为主，少量 Python 辅助脚本。

## 分支与环境
- upstream：官方主仓库，仅拉取、禁止推送；origin：个人 Fork（CanShu6/deepseek-harness），个人推送目标
- 本地 main：只同步官方上游，不写业务；本地 my-dev：个人唯一开发分支，所有二次开发在此进行
- Python 附属脚本环境：conda activate py311

## 核心原则
1. 修改原生框架代码最小侵入，方便长期同步 upstream 官方更新
2. 可读性、可维护性优先，拒绝过度抽象与炫技写法，贴合项目现有代码风格
3. 优先复用 Cordis 插件体系、现有工具方法与通用类型，不重复造轮子
4. 按需实现，不扩展无关逻辑；变更最小化，不随意格式化或清理官方原有代码
5. 所有文件统一 UTF-8（无 BOM）

## TypeScript / 前端规范（主技术栈）
- 2 空格缩进，跟随原生风格；单行 ≤ 120 字符
- 强制 === / !==，空值处理优先 ?.、??
- 自定义函数、组件、外部接口必须完整 TypeScript 类型定义，禁止 any 泛滥
- 插件、服务逻辑与 UI 渲染分层，保持插件化架构思想
- 复杂逻辑拆分独立函数/工具方法，避免超长函数、深层嵌套
- import 分组：内置模块 → 第三方依赖 → 项目内部模块，组间空行，及时清理无用导入
- 禁止硬编码密钥、接口地址、token，统一使用环境变量 / 项目配置层

## Python 脚本规范（附属工具，轻量执行）
- PEP8，4 空格缩进，行宽 120；完整类型注解，公开接口必加
- 异常精准捕获，禁止裸 except，保留原始异常链
- 文件读写强制 encoding=utf-8；路径统一 pathlib，杜绝反斜杠硬编码

## 通用代码约束
- 复杂逻辑、插件生命周期、特殊兼容逻辑必须写注释：设计目的、适配场景、潜在风险
- 修改公共类型、通用工具、插件基类时，全量核对调用处并同步更新类型与注释

## Windows 本地适配
- 终端默认 PowerShell；Git autocrlf=true；路径用正斜杠 / 或 pathlib 自动适配
- 项目、虚拟环境、资源路径杜绝中文、空格、特殊符号

## Git 提交规范与固定工作流
提交格式：`type: short description`（小写开头、简洁明确）
- feat 新增功能 / fix 修复与兼容 / refactor 重构（不改行为）/ style 格式 / docs 文档注释 / test 测试 / chore 依赖配置构建

双远程 Fork 固定同步流程（所有迭代均按此执行）：
```bash
# 1. 拉取官方上游（upstream 只读，全程仅 fetch，永远不向它 push）
git fetch upstream

# 2. 官方更新合并进本地 main，再推送到个人 Fork（origin）
git checkout main && git merge upstream/main && git push origin main

# 3. 切回个人开发分支，合并官方更新（纯本地操作）
git checkout my-dev && git merge main

# ⚠️ 冲突必须本地编译、运行测试通过后再推送
# 4. 推送到个人 Fork（origin）；所有推送仅到 origin，绝不涉及 upstream
git push origin my-dev
```

