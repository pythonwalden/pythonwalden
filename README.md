<div align="center">
  <a href="https://huangzhenyang.cn"><img src="assets/banner.png" alt="黄震阳 · 把模型接到真实工作流。AI Agent 开发、评测与工程约束、真实产品交付。" width="100%"></a>
</div>

<p align="center">
  <a href="https://huangzhenyang.cn"><img src="https://img.shields.io/badge/PORTFOLIO-huangzhenyang.cn-d9512b?style=for-the-badge&labelColor=191813" alt="个人网站"></a>
  <a href="https://campusops.huangzhenyang.cn"><img src="https://img.shields.io/badge/LIVE-CampusOps-2d6a4f?style=for-the-badge&labelColor=191813" alt="CampusOps 在线体验"></a>
  <a href="mailto:2459889854@qq.com"><img src="https://img.shields.io/badge/EMAIL-2459889854%40qq.com-9b5d36?style=for-the-badge&labelColor=191813" alt="邮箱"></a>
</p>

## 你好，我是黄震阳

哈尔滨工业大学计算机技术硕士在读，关注 **AI Agent 的工程落地**：工具调用、知识检索、评测、人机确认与可回退的执行。

比起做一个只会回答的 Demo，我更在意能不能把「理解 → 计划 → 执行 → 确认」的闭环真正接起来，并留下可复查的证据。

**目前开放 AI Agent / 大模型应用开发方向实习。**

---

## 代表项目 · CampusOps

> 一个「手动优先」的校园事务工作台：场地预约、跑腿广场，以及常驻在右侧的辅导员小航。  
> **在线体验**：[campusops.huangzhenyang.cn](https://campusops.huangzhenyang.cn)　·　**源码**：[pythonwalden/CampusOps](https://github.com/pythonwalden/CampusOps)

<a href="https://campusops.huangzhenyang.cn"><img src="assets/campusops.png" alt="CampusOps 线上首页：约场地表单、场地空档与右侧的辅导员小航面板。" width="100%"></a>

- **AI 负责起草，人保留决定权。** 小航先查校园手册并给出引用；需要办理事务时，用 Tool Calling 生成预约 / 跑腿草案，经用户确认后才写入。提交前重新检查可用性，失败可回滚。
- **我不只接模型，也接完整条链路。** 独立负责产品、交互、接口契约、全栈实现和上线：React + TypeScript + Node.js + SQLite，部署在腾讯云 Lighthouse，Caddy + systemd + HTTPS。
- **用证据交付。** 搭建 22 个脚本化离线场景和 108 项自动化测试，覆盖歧义、权限、重试和异常流程；线上又验证了真实模型与人工主路径。

<sub>作品使用合成演示数据，非学校官方系统；22 个离线场景使用脚本化 mock 模型，不代表真实模型准确率。</sub>

---

## 能力地图

| AI Agent 工程 | 全栈交付 | 端侧 AI / 数据 |
| :--- | :--- | :--- |
| Tool Calling · 多轮工具编排 | React · TypeScript · Vite | SenseVoice · LoRA |
| RAG 引用 · 人机确认 | Node.js · Hono · SQLite | RK3588 · RKNN · INT8 |
| 失败回退 · 脚本化评测 | Linux · Caddy · systemd | C++ · ROS · 多模态数据 |

---

## 做过的事

- **重庆天罡智能 · Agent 实习生**（2026.05–2026.08）：参与无人机手势 + 语音双模态控制；清洗 3,465 条语音与 7,822 条手势数据；完成 SenseVoice LoRA 微调（593 条测试集准确率 100%）与 INT8 量化部署（600 条验证样本 SER 0.33%）。
- **河南星火众创 · 网页开发实习生**（2024.08–2024.12）：独立负责 4 个 Vue.js 前端页面，从需求拆解、UI 到上线交付。
- **更多项目**：[个人主页](https://huangzhenyang.cn/#work) 里还有多模态导航、校园生活服务平台与水利知识图谱。

---

## 我怎么用多个 Agent 做项目

> 多 Agent 协作，不等于把判断外包。

1. **先写契约**：把接口、数据边界、验收标准写成文字，不把「感觉差不多」当验收。
2. **再分发**：把前端、测试、审查拆成并行工作包，交给多个 Agent 执行与检查。
3. **跑证据**：类型检查、测试、页面截图、线上请求；不通过就退回。
4. **我来收口**：读 diff、查日志、验证迁移和权限；哪些留下、哪些退回、结果如何，由我决定并承担。

<sub>这说的是我的开发协作方式，不是给 CampusOps 编造一个多 Agent 技术架构。</sub>

---

<p align="center">
  把模型接到真实工作流。<br>
  <a href="https://huangzhenyang.cn"><strong>huangzhenyang.cn</strong></a> · <a href="mailto:2459889854@qq.com">2459889854@qq.com</a>
</p>
