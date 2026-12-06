# 2026 纸艺微缩交互小工具 · AI Agent 复刻 Prompt 合集

本仓库收录了两款真 3D 纸艺微缩年度存档小工具的 **完整工程级复刻 Prompt**，可直接复制给任意 Coding Agent（如 Antigravity、Claude Code、Cursor、Codex 等）从零复刻可离线运行的移动端 / 桌面端 3D 纸艺交互作品。

两份 Prompt 均已固化我们在实战中验证过的核心架构规范与避坑经验（包括 `three@0.187.0` 版本锁定、环形四季不跳转漫步、物理抽书风琴折纸动画、批量选图按序落位、透明隐藏弹窗防点击穿透、纯前端 1080×1440 高清画册导出以及 Playwright 自动化视觉验收）。

---

## 作品一览

| 作品名称 | 核心体验亮点 | 复刻 Prompt |
|---|---|---|
| **《折游 2026》**<br>四季纸艺环形立体书 | 360° 全景四季环形微缩岛（春夏秋冬同屏可见）· 折起春桥/夏亭/秋阶/暖灯冬屋 · 小旅人沿环路连续漫步无跳转 · 每季 1–3 张照片 3D 立体相框拼贴 · 导出 2 张 1080×1440 画册 | [zheyou-2026-popup-island.md](./prompts/zheyou-2026-popup-island.md) |
| **《2026 绕线档案袋》**<br>3D 抽书风琴折纸立体册 | 3D 阳光书桌 + 物理绕线档案袋 · 解线开盖后抽出精装风琴折纸书、12 页逐页立体弹开 · 复古牛皮/丹宁活页/月白棉宣三材质 + 木质印章 · 支持 12 个月照片与自动取色 · 导出 2–3 张 1080×1440 拍立得画册 | [archive-bag-2026-origami-folio.md](./prompts/archive-bag-2026-origami-folio.md) |

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/zheyou-2026-preview.jpg" alt="折游 2026 纯净 3D 全景效果" width="100%" />
      <br />
      <sub><strong>《折游 2026》</strong> · 360° 四季纸艺环形立体岛</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/archive-bag-2026-preview.jpg" alt="2026 绕线档案袋 3D 折纸书效果" width="100%" />
      <br />
      <sub><strong>《2026 绕线档案袋》</strong> · 3D 书桌与 12 页可抽出风琴折纸书</sub>
    </td>
  </tr>
</table>

---

## 如何使用本仓库复刻

1. 打开你想复刻的 Prompt 文件：
   - 复刻四季立体书小游戏 → [prompts/zheyou-2026-popup-island.md](./prompts/zheyou-2026-popup-island.md)
   - 复刻绕线档案袋折纸册 → [prompts/archive-bag-2026-origami-folio.md](./prompts/archive-bag-2026-origami-folio.md)
2. 将全文复制发送给你的 Coding Agent（建议开启终端执行、文件编辑与 Playwright 浏览器自检能力）。
3. 如需接入离线背景音乐与特效音，可在 `dist/audio/` 放入对应 MP3；若无外部音频，Prompt 已要求 Agent 自动降级为 Web Audio 过程式纸张拟音与和弦，开箱即响。
4. 如需改编成其他主题（例如「旅行手账立体岛」「情侣周年档案袋」「毕业纪念折纸册」），只需替换 Prompt 中的年份、文案、四季/月份主题与色板即可。

---

## 开源致谢与许可

- 3D 纸艺微缩渲染管线、PCSS 柔影、移轴景深与过程式纸艺音效参考并基于开源项目 [`github.com/xikhar/papercraft`](https://github.com/xikhar/papercraft)（MIT License）与 [`three.js`](https://github.com/mrdoob/three.js) `r187`（MIT License）。
- 原作演示配乐与特效音由 Google Flow Music（Lyria 3.5）生成。
- 本仓库提示词与说明文档基于 [MIT License](./LICENSE) 开源，欢迎自由复刻、二创与分享！
