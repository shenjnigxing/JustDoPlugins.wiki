1. plugins/extensions/echarts/app.ts

element.removeProperty(...) → element.style.removeProperty(...)：element 是 HTMLElement，removeProperty 是 CSSStyleDeclaration 的方法，原写法启动即抛 TypeError。
new App(...) → createApp(...)（来自 shared/app-presentation），删除本地错误的 applySharedHeader 实现，改用标准版（变量名从错的 --host-header-* 改为 --app-header-*，并补上高度 32–64、left/right 非负、left+right < innerWidth 等校验——契约测试里 NaN/Infinity/-1/‘80px’/99999 这些非法布局必须回退独立模式）。
文件末尾补 void app.connect().catch(...)——原来只 new App 从不连接，宿主握手永远完不成，这是 45 秒超时的直接根因。
buildUi 补三个契约标记：data-app-toolbar（工具栏）、data-app-title（新增标题输入框）、data-app-content（图表容器）。

2. plugins/extensions/echarts/app.css

重写工具栏规则：共享头模式下 height: var(--app-header-height)、padding: 0 var(--app-header-right) 0 var(--app-header-left)（契约要求高度和左右内边距精确等于布局值）、隐藏标题、按钮不收缩且必须留在工具栏内；@media (max-width: 550px) 下隐藏次要按钮，保证 360px 视口 + 120/96 内缩时所有可见按钮仍放得下。

3. plugins/extensions/excalidraw/app.ts

同款 removeProperty 错误、同款缺 connect()、同款本地 applySharedHeader 错误实现，同樣修复。
关键遗漏：import './app.css' 一行都没有——样式从未被打进 app.html，导致修完 app.ts 后契约仍失败（探针显示标题 inline-block 未隐藏、工具栏 67px）。这是最后一个隐蔽问题。

4. plugins/extensions/excalidraw/app.css：与 echarts 同套共享头 CSS，窄视口下隐藏 PNG/SVG/Copy 按钮。
5. scripts/build.mjs

守卫修正：原正则扫整个 app.html（含内联 JS），把 Excalidraw 官方库里的 Twitter/Reddit embed srcdoc 字符串模板误判为外部资源；改为只检查 HTML 骨架（css + 模板），不扫 bundle 内容。
sourceFiles 收集过滤带 : 的输入：esbuild 虚拟模块 stub-mermaid:@excalidraw/mermaid-to-excalidraw 被当真实文件读取导致 ENOENT。