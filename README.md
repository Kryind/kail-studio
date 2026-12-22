# kail-studio
my project

## [Winter Light · 冬夜](winter-light/index.html)

用 Canvas 绘制的薄荷绿圣诞树。13,766 个粒子从下往上聚成树形，1,223 个光点随树转动。拖动可调整角度，点击「再看一次」重播。开启系统的减少动态效果选项后，树会静止，仍可手动旋转。

下载 [index.html](winter-light/index.html) 后直接用浏览器打开。无需安装依赖，页面不请求外部资源。

### 自定义

- 在 `colors` 和 `beads` 中调整枝叶和灯光颜色。
- 在 `initTree` 中调整枝条密度与灯串圈数。
- 在 `draw` 中调整转速和成形时长。

已用模拟 Canvas 检查绘制、拖动及重播逻辑。手机端布局与帧率尚未实测。
