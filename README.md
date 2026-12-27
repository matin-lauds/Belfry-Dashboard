# 管理员后台设计

**简体中文** · [English](README.en.md)

一套以运营数据和记录处理为核心的深色后台设计规范。配套示例用原生 HTML、CSS 和 JavaScript 串起 **查看用量 → 筛选记录 → 打开详情 → 编辑状态** 的完整操作，适合设计评审、前端原型和现有后台改版。

[示例源码](admin-dashboard-design/assets/index.html) · [视觉规范](admin-dashboard-design/references/visual-system.md) · [组件与数据约定](admin-dashboard-design/references/component-patterns.md) · [验收清单](admin-dashboard-design/references/verification.md)

## 本地预览

```sh
git clone https://github.com/matin-lauds/admin-dashboard-design.git
cd admin-dashboard-design
```

用现代浏览器直接打开 `admin-dashboard-design/assets/index.html`。示例不依赖 npm、外部字体、网络接口或账号。若需通过 HTTP 预览，在仓库根目录运行以下命令，再打开 [本地示例](http://127.0.0.1:8000/)。

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory admin-dashboard-design/assets
```

Windows 可将 `python3` 换成 `py -3`。所有数据均为虚构，编辑只影响当前页面，刷新后恢复初始值。

## 用一条记录检查交互

1. 在 **Overview** 比较存储用量、请求额度和带宽。带宽为 114 GB / 100 GB，文字保留 114%，图形填充到上限。缺失的外部指标显示为破折号，并解释原因。
2. 进入 **Records**，选择 **Pending**，在搜索框输入 `REC-002`。结果应只剩下 *Sample document*。搜索支持名称和编号，忽略大小写。
3. 点击记录名称进入详情。返回列表后，筛选条件和搜索词仍然保留。行末的 **Edit** 可直接打开编辑对话框。
4. 将状态改为 **Active** 并保存。该行会离开 Pending 列表。切换到 **All** 即可看到新状态。用 **Cancel** 或 Esc 退出时，原状态应保持不变。

概览中的 128 条记录是独立的演示快照。列表只有 3 条样本，编辑列表不会重算概览。**Refresh** 仅演示反馈消息。

## 布局与组件

| 区域 | 设计与实现 |
| --- | --- |
| 页面框架 | 236 px 吸顶侧栏、三张核心指标卡和双列资源区。背景、画布、卡片与浮层使用四档石墨灰。 |
| 用量 | 8 px 进度条和 88 px 环形图配合数值、单位及上限。状态同时使用文字和颜色。 |
| 记录列表 | 分段筛选和带标签的搜索框共同限定结果。查看详情与编辑使用两个独立按钮。 |
| 详情与反馈 | 语义化表格、原生 `dialog`、保存提示。列表重绘后，焦点回到可用的编辑按钮或搜索框。 |

[dashboard.css](admin-dashboard-design/assets/dashboard.css) 定义以下断点。宽度继续减小时，前面各项调整仍然生效。

| 视口宽度 | 布局变化 |
| --- | --- |
| ≤ 960 px | 资源卡片收为单列。 |
| ≤ 900 px | 侧栏转为横向导航，主指标单列，辅助统计两列。 |
| ≤ 640 px | 搜索框占满一行，记录正文和操作按钮可换行。 |
| ≤ 480 px | 缩小资源区、环形图卡片和弹窗的内边距。 |

## 接入现有后台

- **隔离样式。** 示例包含 `:root` 和通用元素选择器。将变量及重置规则限定在管理端入口，保留公共网站的原有主题。
- **接入真实数据。** 用已授权的查询替换 [dashboard.js](admin-dashboard-design/assets/dashboard.js) 中的样本，明确指标的时间范围、更新时间和单位。分别处理加载中、无数据、筛选无匹配、请求失败及过期快照。
- **保存与导航。** 让详情地址可回退并保留筛选条件。避免旧搜索响应覆盖新结果。由服务端校验对象权限和目标状态，成功后更新列表与相关统计并写入审计记录。
- **验收。** 使用键盘完成一次筛选和编辑，检查空结果、超长名称、200% 缩放和减少动态效果。模拟保存失败时，应保留输入并提供重试入口。

示例仅切换当前页面内的面板，没有实现登录、服务端授权、持久化或分析 API。可用 Node.js 执行 `node --check admin-dashboard-design/assets/dashboard.js` 检查脚本语法，交互仍需在浏览器中验证。

## 在编程助手中使用

将仓库内的 [`admin-dashboard-design/`](admin-dashboard-design/) 整个目录复制到目标项目的 `.agents/skills/`，保留 [`SKILL.md`](admin-dashboard-design/SKILL.md)、`assets/` 和 `references/` 的相对位置。如需跨项目使用，可安装到 `~/.agents/skills/`。下面的示例可直接用于 Codex。

> $admin-dashboard-design 沿用现有权限和路由，为用量概览和记录详情增加超额、缺失数据与保存失败状态，并验证窄屏下的键盘操作。

## 许可证

[MIT](LICENSE)。
