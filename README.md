# 秘书模式迁移包

把「秘书模式」Agent 预设迁移到另一台 DSH 安装机（含完全离线的机器）。
「秘书模式」是一个DeepSeek Harness自创模式，借鉴自super agent逻辑，主进程尽量不直接工作，由分派子进程进行协同。

**核心结论：预设本身零外部依赖**——它引用的全部插件（`@deepseek-ai/dsh-*`）都随 DSH 自带，
所以预设可以纯文本方式离线安装，不需要联网、不需要 npm。记忆功能是可选的第三方插件，
本包已备好离线文件（`memory-plugin/`，约 124 MB）。

## 包内容

```
secretary/
├── README.md                          ← 本文件
├── bundle/                            ← 在线安装路径用（plugin_manager install_bundle）
│   ├── package.json
│   └── cordis.patch.yml               ← 预设声明（离线片段与其内容相同）
├── offline/
│   ├── profile-patch-snippet.yml      ← 离线路径①：预设声明，整段并入目标机 profile
│   └── profile-settings-snippet.yml   ← 离线路径②：maxDepth=3 + 默认预设
├── skills/
│   └── secretary-mode.md              ← 可选技能（persona 已内嵌同样行为，冗余备份）
└── memory-plugin/                     ← 可选：项目记忆插件离线三件套
    ├── @yolk_vat-y/                   ←   dsh-project-memory 0.6.12（save_lesson/remember 等工具）
    ├── pdfjs-dist/                    ←   硬依赖（PDF 索引用）
    └── leanvec/                       ←   可选依赖（向量检索加速，87 MB，缺了会降级，可删）
```

## 安装步骤（目标机）

### 第 1 步：装预设（必选，完全离线可完成）

1. 找到目标机的 profile 目录：
   - 桌面版默认：`%USERPROFILE%\.dsh\profiles\<profile名>\`（本包来自 `desktop` profile；
     实际 profile 名以目标机 `%DSH_PROFILE%` 环境变量或设置界面为准）。
2. 打开其中的 `cordis.patch.yml`（没有就新建，内容为一对空括号 `[]` 加注释亦可）。
3. 把 `offline/profile-patch-snippet.yml` 的**全部内容**并入该文件的顶层 YAML 数组
   （该片段本身就是一个 `- insert:` 条目，粘贴到数组末尾即可；注意保留文件里已有的其他行）。

### 第 2 步：委派深度（必选）

把 maxDepth 设为 3，否则 Worker 无法再派孙代理（默认 1 会拒绝嵌套调用）：

- **首选（设置界面）**：设置 → 插件 → Subagent → 限制 → maxDepth = 3。
- **或（离线手改）**：把 `offline/profile-settings-snippet.yml` 的条目并入 `cordis.patch.yml`。
  ⚠️ 补丁对同 id 行是**整体替换 config**：若目标机已有 `subagent` 或 `agent-preset-registry`
  行，请把字段并进那一行，不要添加重复 id。

设置改动在下一次委派时即生效，无需重启。

### 第 3 步：默认模式（可选）

让新会话直接以秘书模式启动：设置界面把默认 Agent 预设选为「秘书模式」，
或使用上面 settings 片段里的 `selectedDefault: secretary`。

### 第 4 步：技能（可选）

把 `skills/secretary-mode.md` 复制到目标机的
`%USERPROFILE%\.dsh\skills\secretary-mode\SKILL.md`（目录名必须是 `secretary-mode`，
文件名必须是 `SKILL.md`）。persona 已内嵌同样行为，这层只是冗余备份，跳过也不影响模式运行。

### 第 5 步：记忆插件（可选）

persona 的「写入记忆」指令依赖 `save_lesson` / `remember` / `query_memory` 工具，
它们来自第三方插件 `@yolk_vat-y/dsh-project-memory`（非 DSH 自带）：

- **目标机能联网**：直接在插件市场（dshmarket 索引）安装 `@yolk_vat-y/dsh-project-memory`，最省事。
- **完全离线（尽力而为）**：把 `memory-plugin/` 下三个目录复制到目标机
  `<profile>\node_modules\` 下（`@yolk_vat-y` 目录整体对准同名目录），重启 DSH。
  若加载失败也不影响秘书模式其余功能——persona 已做降级：被要求写入记忆时
  会说明工具缺失，并提议改写到工作区文件。`leanvec`（87 MB）只为向量检索提速，可以不带。

### 在线机的备选路径

目标机若能访问 npm 源：把 `bundle/` 整个目录拷过去，用插件管理器
`install_bundle` 指向该目录安装；之后仍需做第 2、3 步。离线机请走第 1 步的文本路径。

## 验证清单

1. 重启 DSH（或直接新建会话），输入框的模式下拉里出现「秘书模式」。
2. 选秘书模式开新会话，派一个可拆分任务，确认：秘书本人不动手、子代理照常干活，
   子代理还能再派孙代理（验证 maxDepth=3 链路：Router → Worker → 孙）。
3. 发一张图让它解读——主会话不该自己读图，应派子代理读并以纯文字回报。
4. （装了记忆插件时）说"写入记忆"，确认有落盘确认回复。

## 版本注意

预设引用的插件包名与 DSH 捆绑版本对应。若目标机 DSH 版本较旧、缺少某个包
（最可能是 `@deepseek-ai/dsh-workflow-ptc` / `@deepseek-ai/dsh-tool-workflow`），
该预设行会以「带诊断信息的状态」留在模式列表里、无法激活。处理：按诊断信息
把对应插件行从预设声明里删掉（workflow 相关共两行），其余功能不受影响；
或升级目标机 DSH 到与本机相近的版本。
