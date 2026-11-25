# 主题工坊 (`ChickenSoup.ThemeStudio`)

Alife 客户端的独立前端壳插件：在不破坏宿主核心组件与服务的前提下，通过 `[Module(GlobalUI = typeof(ThemeStudioGlobalUI))]` 提供一套完整的玫瑰信笺 / 月光夜曲 / 清白极简前端界面，内置古典黑胶唱机并支持随时一键无损切回原生界面。

## 核心特性

1. **极简 `62px` 左栏、对角钢笔玫瑰与标题栏融合**
   - 顶部放置微斜猫爪徽记与角色首字圆角小徽（支持快速切换角色、唤醒/停止与新建角色，以及自定义用户与角色头像）。
   - 主画布左下角与右上角绘制 `0.48–0.9px` 钢笔线条玫瑰荆棘花纹（`pointer-events: none` 全程可穿透），由主题变量 `--rose-opacity` 驱动，在极简主题下自动淡隐。
   - 支持无边框窗口标题栏融合（`WindowChromeService`），底部常驻 4 枚工具按钮：主题轮切、古典音效开关、实时运行日志、切回原生界面。

2. **三套可切换主题与沙龙信笺视觉**
   - `romantic-day`（玫瑰浅）：暖羊皮纸基底 + 干枯玫瑰 + 香槟金。
   - `romantic-night`（月光深）：深靛夜色基底 + 月华玫瑰粉 + 星辉香槟金。
   - `minimal-white`（清白）：纯净白灰极简主题，自动隐去玫瑰花纹并回归平直极简控件样式。
   - **墨水细线按钮与翻折邮戳气泡**：仅在**玫瑰浅**与**月光深**生效，采用空心微环主按钮、底部居中墨水细线次按钮，以及带发言侧细墨线、非头像侧上角翻折纸角与底角迷你邮戳的信笺气泡。

3. **标准沙龙微动效、THR10 拨杆与纯 Web Audio 拟物声效**
   - 全站开关采用线条化老款 THR10 钮子拨杆 + 微光圆点指示灯。
   - **标准沙龙微动效**：增量新消息「落纸」入场（`210ms`）、主视图/子标签切页轻淡入（`180ms`）与邮戳气泡悬停静谧显深，支持手动减弱动效与系统 `prefers-reduced-motion` 无障碍降级。
   - **纯 Web Audio 沙龙拟物声效**：内置 8 类合成音色及 `45ms` 同音防叠音节流——极清透精密机械拨杆（自动区分开/关）、干爽纸笺一划发信、极简水墨微滴回信、书房柔木点按、黑胶落针触盘与微尘、纸页贴附、轻抹撤回及温和低木报错提醒。

4. **全覆盖原版页面与实用增强**
   - **对话与手札**：60ms 节拍增量流式气泡更新、折叠思考条、节拍器输入态、消息前缀/最大条数/展开思考/清理视图、回到最新消息、附件草稿分角色保存、图片悬停预览、上传与 `Ctrl+V` 粘贴文件/截图、气泡本地图片直显与大图灯箱（支持兼容 `ChickenSoup.ChatInputAttach`）。
   - **对话历史**：全部/对话/提示/记忆筛选、`[记忆存档]` 标记、单条编辑/删除，以及**关键词搜索与导出 Markdown**。
   - **世界群聊**：运行时无硬依赖发现 `Alife.Function.VirtualWorld`，支持群聊消息查看、广播发送与清空。
   - **角色设定与功能模块**：基础档案读写、激活/停止/打断/删除、两列模块卡片网格（卡片右上角紧凑拨杆直接启停角色模块）+ 右侧滑出宽抽屉 `AutoFormUI` 参数编辑台。
   - **第三方扩展承接**：自动发现 `[CharacterMenu]` 与 `[SystemMenu]` 扩展（含自定义 `EditorUI`），通过宿主 `<DynamicComponent>` + `PluginErrorBoundary` 安全挂载；适配 `[GlobalUI]` 浮层与 `1chuxin.TokenStats` 顶栏停靠。
   - **插件工坊与系统管理**：插件市场（12 条分页/筛选/排序/详情抽屉/版本切换/批量操作/一键升级/安全须知）、插件环境（同步/重编/打开目录/快捷卸载）、全局模块中心、系统配置（含「主题工坊设置」分组）、界面管理、镜像配置、7 步初始引导与实时日志（支持复制全部）。

5. **现代极简线条黑胶唱机**
   - `requestAnimationFrame` 惯性旋转与 S 形唱臂落针动画，支持单击播停、上下曲/播放模式切换、自由拖动停泊、滚轮调音切曲与可穿透悬浮 HUD。
   - 通过本地回环 HTTP `Range 206` 音频流服务播放 `Resources/Music/` 内置古典曲目，并支持曲库管理抽屉（导入本地音频 `.mp3/.wav/.ogg/.flac/.m4a/.aac/.opus`、删除曲目与恢复默认内置曲目）。

## 使用与切换方式

- 默认进入独立前端后，可点击左栏底部右下角的 **「切回原生界面」** 图标（或系统配置中的「切回原生界面」按钮）立即返回 Alife 原生界面。
- 返回原生界面后，点击原生侧栏中的 **「主题工坊」** 按钮（`ThemeStudioSideBarUI`）即可随时切回独立前端。
- 插件独立配置持久化于 `storage/ThemeStudio/settings.json`。

## 目录结构

```text
ChickenSoup.ThemeStudio/
├── manifest.json
├── README.md
├── ThemeStudioModule.cs
├── ThemeStudioConfig.cs
├── ThemeCatalog.cs
├── MusicLibraryService.cs
├── LocalAudioServer.cs
├── WindowChromeService.cs
├── HostBridgeService.cs
├── ThemeStudioSideBarUI.cs
├── ThemeStudioGlobalUI.cs
└── Resources/
    ├── Music/                  # 内置古典 MP3 曲目
    └── ui/
        ├── theme-studio.html
        ├── theme-studio.css
        └── theme-studio.js
```

## 部署与兼容性说明

- 仅需将 `.cs`、`manifest.json`、`README.md` 与 `Resources/` 目录放置于 `<Alife 客户端目录>/storage/Plugins/ChickenSoup.ThemeStudio`（请勿放入 `.csproj`、`bin/`、`obj/`）。
- 兼容 Alife `net10.0` 客户端插件体系；若客户端曾编译过旧版本缓存，部署后请在「插件环境」点击「清除并重新编译所有插件」或清理 `Runtime/CompiledPlugins/ChickenSoup.ThemeStudio.*`。

## 版本记录

- **v1.0.0**：正式发布，提供完整独立前端壳、三套主题、翻折邮戳便签气泡、墨水细线按钮、标准沙龙微动效、全套 Web Audio 拟物声效、本地黑胶流媒体唱机、全量宿主能力桥接与第三方扩展 `<DynamicComponent>` 隔离挂载。
