# 主题工坊 (`ChickenSoup.ThemeStudio`)

Alife 客户端的独立前端壳插件：在不破坏宿主核心组件与服务的前提下，通过 `[Module(GlobalUI = typeof(ThemeStudioGlobalUI))]` 提供六套完整主题界面（玫瑰浅、月光深、清白与三套赛博光学玻璃），内置古典黑胶唱机/赛博电台，并支持随时一键无损切回原生界面。

## 核心特性

1. **极简 `62px` 左栏、对角钢笔玫瑰与标题栏融合**
   - 顶部放置微斜猫爪徽记与角色首字圆角小徽（支持快速切换角色、极简微旋钮快捷唤醒/停止与新建角色，以及自定义用户与角色头像）。
   - 主画布左下角与右上角绘制 `0.48–0.9px` 钢笔线条玫瑰荆棘花纹（`pointer-events: none` 全程可穿透），由主题变量 `--rose-opacity` 驱动，在清白与赛博主题下自动淡隐。
   - 支持无边框窗口标题栏融合（`WindowChromeService`），底部常驻 4 枚工具按钮：主题轮切、拟物音效开关、实时运行日志、切回原生界面。

2. **六套可切换主题：沙龙信笺与赛博光学玻璃**
   - `romantic-day`（玫瑰浅）：暖羊皮纸基底 + 干枯玫瑰 + 香槟金。
   - `romantic-night`（月光深）：深靛夜色基底 + 月华玫瑰粉 + 星辉香槟金。
   - `minimal-white`（清白）：纯净白灰极简主题，自动隐去玫瑰花纹并回归平直极简控件样式。
   - **三套赛博光学玻璃主题**（`cyber-neon` 赛博青、`cyber-yellow` 赛博黄、`cyber-pink` 霓虹粉）：柔和流光透射半透磨砂光学玻璃面板（无背景点阵），配套顶栏 `ALIFE` 赛博故障解码徽标与主画布全息水印。
   - **墨水细线按钮与翻折邮戳气泡**：仅在**玫瑰浅**与**月光深**生效，采用空心微环主按钮、底部居中墨水细线次按钮，以及带发言侧细墨线、非头像侧上角翻折纸角与底角迷你邮戳的信笺气泡。
   - **主题定制唤醒进度浮层**：古典浪漫采用「信笺折角 + 黑胶落针」，赛博三色采用「切角光学玻璃 + 单直线激光扫头进度」，清白采用极简横向直线进度。

3. **标准沙龙微动效、THR10 拨杆与纯 Web Audio 拟物声效**
   - 全站开关采用线条化老款 THR10 钮子拨杆 + 微光圆点指示灯。
   - **标准沙龙微动效**：增量新消息「落纸」入场（`210ms`）、主视图/子标签切页轻淡入（`180ms`）与邮戳气泡悬停静谧显深，支持手动减弱动效与系统 `prefers-reduced-motion` 无障碍降级。
   - **纯 Web Audio 沙龙拟物声效**：内置 8 类合成音色及 `45ms` 同音防叠音节流——极清透精密机械拨杆（自动区分开/关）、干爽纸笺一划发信、极简水墨微滴回信、书房柔木点按、黑胶落针触盘与微尘、纸页贴附、轻抹撤回及温和低木报错提醒。

4. **全覆盖原版页面与实用增强**
   - **对话与手札**：60ms 节拍增量流式气泡更新、折叠思考条、节拍器输入态、消息前缀/最大条数/展开思考/清理视图、回到最新消息、附件草稿分角色保存、图片悬停预览、上传与 `Ctrl+V` 粘贴文件/截图、气泡本地图片直显与大图灯箱（支持兼容 `ChickenSoup.ChatInputAttach`）。
   - **对话历史**：全部/对话/提示/记忆筛选、`[记忆存档]` 标记、单条编辑/删除，以及**关键词搜索与导出 Markdown**。
   - **世界群聊**：运行时无硬依赖优先对接 `Alife.Function.Neighbor`（邻里通讯）并向下兼容旧版 `Alife.Function.VirtualWorld`，支持群聊消息查看、广播发送与清空。
   - **角色设定与功能模块**：基础档案读写、激活/停止/打断/删除、两列模块卡片网格（卡片右上角紧凑拨杆直接启停角色模块）+ 右侧滑出宽抽屉 `AutoFormUI` 参数编辑台。
   - **第三方扩展承接**：自动发现 `[CharacterMenu]` 与 `[SystemMenu]` 扩展（含自定义 `EditorUI`），通过宿主 `<DynamicComponent>` + `PluginErrorBoundary` 安全挂载；适配 `[GlobalUI]` 浮层与 `1chuxin.TokenStats` 顶栏停靠。
   - **插件工坊与系统管理**：插件市场（12 条分页/筛选/排序/详情抽屉/版本切换/批量操作/一键升级/安全须知）、插件环境（同步/重编/打开目录/快捷卸载）、全局模块中心、系统配置（含「主题工坊设置」分组）、界面管理、镜像配置、7 步初始引导与实时日志（支持复制全部）。

5. **黑胶唱机与赛博收音机**
   - 赛博夜使用收音机外观，CH 对应本地歌单序号，琥珀色游标跟随播放进度，旋钮指示音量。轻点或按空格、回车切换播放，滚轮切歌，按住可拖动。切换主题时保留播放进度。
   - 赛博夜的按键、收发消息、调频等音效来自 Sound 生成的效果音，经裁剪、调速、混合和电平调整后存于 Resources/ui/cyber-sfx.wav。音效开关与音乐静音相互独立。减弱动效会停用信号柱、扫频及界面入场动画。
   - `requestAnimationFrame` 惯性旋转与 S 形唱臂落针动画，支持单击播停、上下曲/播放模式切换、自由拖动停泊、滚轮调音切曲与可穿透悬浮 HUD。
   - 通过本地回环 HTTP `Range 206` 音频流服务播放 `Resources/Music/` 内置古典曲目，并支持曲库管理抽屉（导入本地音频 `.mp3/.wav/.ogg/.flac/.m4a/.aac/.opus`、删除曲目与恢复默认内置曲目）。

6. **同皮肤极简快捷悬浮对话窗**
   - 默认通过全局热键 `Alt+Space` 在鼠标附近智能锚定呼出（自动适配多显示器 DPI 与工作区边界），支持按 `Esc` 隐藏（仅隐藏窗口、不销毁宿主，二次呼出秒开）。
   - 外观实时跟随主题工坊当前选定的全部六套主题与减弱动效设置，提供顶部置顶锁、左栏角色快速切换与「展开到主窗」一键跳转。
   - 支持 `60ms` 节拍增量流式对话同步、忙碌/打断状态联动与中文输入法组合态安全提交（`IME` 选词回车不误发送）；系统配置页支持快捷浮窗总开关、自定义快捷键、实时占用校验及一键呼出测试。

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
├── HostThemePreference.cs
├── GlobalHotkeyService.cs
├── QuickOverlayService.cs
├── ChatStatisticsAdapter.cs
├── AntigravityAcpBridgeAdapter.cs
├── NativeMediaPreviewAdapter.cs
├── ThemeStudioSideBarUI.cs
├── ThemeStudioGlobalUI.cs
└── Resources/
    ├── Music/                  # 内置古典 MP3 曲目
    └── ui/
        ├── theme-studio.html
        ├── theme-studio.css
        ├── theme-studio.js
        ├── quick-chat.html      # 快捷悬浮对话窗前端
        └── cyber-sfx.wav        # 赛博主题界面音效
```

## 部署与兼容性说明

- 仅需将 `.cs`、`manifest.json`、`README.md` 与 `Resources/` 目录放置于 `<Alife 客户端目录>/storage/Plugins/ChickenSoup.ThemeStudio`（请勿放入 `.csproj`、`bin/`、`obj/`）。
- 兼容 Alife `net10.0`（含 v5.8.1–v5.8.6+）客户端插件体系；若客户端曾编译过旧版本缓存，部署后请在「插件环境」点击「清除并重新编译所有插件」或清理 `Runtime/CompiledPlugins/ChickenSoup.ThemeStudio.*`。

## 版本记录

- **v1.0.14**（2027-01-02）：全面对齐 Alife v5.8.6 客户端新接口与主题令牌——新增 `SettingsItem`（系统扩展设置）与 `CharacterCreationOption`（如预设角色，复用 `ClientDataStore.CreateCharacterAsync` 完整事务）官方扩展位挂载；对齐「保存到全局」明确提示并取消仅当前角色独立覆盖；补全全部 65 个新版 `--alife-*` 语义令牌映射并修正主题工坊开启时原生弹窗/抽屉的 `color-scheme` 选择器作用域；新增 [HostThemePreference.cs](file:///c:/Users/Administrator/Desktop/alife/ChickenSoup.ThemeStudio/HostThemePreference.cs) 适配 `UIThemeSystem` 8 套多主题与同极性无损保护（向下兼容旧版 `IsDark`/`SetDark`）。
- **v1.0.13**（2027-01-02）：适配 Alife v5.8.6+ 新拆出的 `Alife.Function.Neighbor`（邻里通讯 v5.0.0）世界群聊插件，优先反射对接 `NeighborService.SendFromUser` 与 `GroupChatLog.Changed` 实时刷新且不重复记账，保留对旧版 `Alife.Function.VirtualWorld` 的向下兼容，并同步更新前端世界群聊状态检测与引导文案。
- **v1.0.12**（2027-01-01）：新增「同皮肤极简快捷悬浮对话窗」（`GlobalHotkeyService` + `QuickOverlayService` + `quick-chat.html`），支持全局热键 `Alt+Space` 鼠标多屏锚定呼出、跟随六套主题换肤、置顶与多角色切换、展开至主窗、`Esc` 隐藏、`60ms` 流式对话同步与 `IME` 安全提交，并在系统配置页提供开关、快捷键自定义与一键呼出测试；修复透明 WebView2 宿主非 UI 线程反射刷新与窗口释放导致的 `TargetInvocationException`。
- **v1.0.11**（2026-12-31）：修复独立壳嵌套在 `#app/.overlay-layer` 内时 `syncTokenStatsDock` 误隐停靠锚点导致 `1chuxin.TokenStats` 用量圆环消失的回归问题，并适配 `TokenStats v5.1.0`。
- **v1.0.10**（2026-12-29）：优化原生媒体/附件反射与消息级缓存及大文本截断预览，修复流式水合竞态、附件共存、路径剥离、历史并发校验与插件热重载清理。
- **v1.0.9**（2026-12-28）：全面接入 Alife v5.8.3 原生多类型文件预览与附件生态（零强依赖运行期反射对接 Alife.Function.UIUtility 与 Alife.Function.ChatWindow，并保留旧版兜底）；聊天气泡与待发附件升级支持图片 100%–800% 缩放拖拽预览、音视频原生播放器预览、文本/代码解码展示与资源管理器文件定位；新增聊天区文件/文件夹拖放上传与「+ 文件夹」快捷选择，同步支持 AI 主动展示附件（ShowAttachment）与对话/历史多模态富内容渲染，同时完整适配六套主题配色与明暗对比度。
- **v1.0.8**（2026-12-25）：全面适配 Alife v5.8.1（新版 `UIThemeSystem.SetTheme` 明暗联动、新版 `.character-loading` 启动弹窗精准接管与外部悬浮挂件层级隔离）；新增赛博青 / 赛博黄 / 霓虹粉三套无点阵光学玻璃主题、`ALIFE` 故障解码字标与赛博电台；角色浮窗升级极简微旋钮开关，唤醒进度浮层支持古典黑胶落针与赛博单直线激光进度；彻底隔离 AntDesign 浅色全局字色污染并修复赛博与月光深多处对比度问题。
- **v1.0.0**–**v1.0.7**：见市场清单发布历史。
