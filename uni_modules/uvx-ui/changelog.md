## 1.0.3 (2026-12-13)
- 新增 Signature 保存到相册能力（Web 端弹出长按保存提示）和 NumberBox 的 disableColor 属性
- 适配支付宝小程序（QRCode、Barcode、Signature 画布组件及多个组件的属性兼容）
- 修复 Text 放入 Cell 值插槽后标题被挤没、外边距不生效及微信小程序长文本不换行的问题
- 修复 Input/Textarea/Search 在表单中占不满宽度、LoadMore 挤出兄弟节点的问题
- 重构 Subsection 选中态为独立滑块，修复快速切换残留选中背景、分段模式边框有缝、App 端文字先于滑块变色的问题
- 修复 Picker 暗色模式越界拖拽露白和 Calendar 选中背景残留的问题
- 修复 Subsection、Tabs、Vtabs、Grid、ScrollList、Album、Parse 在小程序端无法测量节点尺寸的问题
- 修复 Swiper 卡片式在安卓端不生效的问题
- 优化 DatetimePicker 默认可选范围、Switch 禁用态样式及禁用文字与背景配色
- 新增 Switch 两态自定义图标能力（active-icon/inactive-icon 属性与插槽）
- 新增 Alert 的 show 显隐属性与 close 关闭事件
- 修复安卓端按压后残留异常色的问题
- 修复 Page 容器内嵌 List 等滚动组件无法滚动的问题
- 修复 List、Waterfall 多实例同页时被均分压裁的问题
- 修复 Grid、Row、Form 等组件设置外边距右侧失效的问题
- 优化 LineProgress 低进度时百分比文字单行渐显
- 修复 WEB 端自定义导航页底部露白的问题
## 1.0.2 (2026-12-06)
- 修复弹层内 Picker 滚轮、Calendar 年月选择无法滑动的问题
- 修复 Text/Input/Textarea/Search/LoadMore 多实例同页时内容上下被压裁的问题
- 修复 Input/Textarea 未传入 formatter 时控制台 Missing required prop 告警（全库带默认值 Props 属性改为可选）
- 优化 Button 点击态与 Swiper 视频轮播的跨平台兼容性
## 1.0.1 (2026-10-21)
- 新增 Barcode 条形码、Signature 签名板和 RegionPicker 地区选择组件
- 优化 QRCode 图片导出能力及多个组件的跨平台兼容性
- 修复 Vtabs 在 Web 端程序化滚动后锁定的问题
- 修复 DatetimePicker 未传入过滤器或格式化器时的类型问题
## 1.0.0 (2026-10-08)
首次发布
