<div align="center">
  <a href="https://huangzhenyang.cn"><img src="assets/banner.png" alt="黄震阳的个人网站：一些关于我的卡片。AI Agent、CampusOps、粉红海星小小派。" width="100%"></a>
</div>

<p align="center">
  <a href="https://huangzhenyang.cn"><img src="https://img.shields.io/badge/WEBSITE-huangzhenyang.cn-e6532e?style=for-the-badge&labelColor=1b2a22" alt="个人网站"></a>
  <a href="https://campusops.huangzhenyang.cn"><img src="https://img.shields.io/badge/LIVE-CampusOps-1b2a22?style=for-the-badge&labelColor=ff8654" alt="CampusOps 在线体验"></a>
  <a href="mailto:2459889854@qq.com"><img src="https://img.shields.io/badge/EMAIL-2459889854%40qq.com-c45778?style=for-the-badge&labelColor=1b2a22" alt="邮箱"></a>
</p>

## 嗨，我是黄震阳。

在哈尔滨读计算机技术硕士，本科在郑州大学读计算机科学与技术。2003 年出生，江苏南通人。

喜欢把脑子里冒出来的小点子，做成真的能点开、能用的东西。

最近在做的事都跟 **AI Agent** 有关：模型怎么查资料、怎么调用工具、怎么和人一起把事情办成。

---

## 五张小卡，认识我

| 卡片 | 上面写着 |
| :---: | :--- |
| **01 人物** | 工科生的底色，也爱想些产品和小设计。 |
| **02 项目** | **CampusOps**：约场地、发跑腿、接单，还有一位会查手册、能代填的辅导员「小航」。 |
| **03 现在** | 在读研，在做 AI Agent，也还在学着把东西做得更好。 |
| **04 实习** | 重庆天罡智能 · Agent 实习生；河南星火众创 · 网页开发实习生。 |
| **05 学习** | 网络安全、Python、PyTorch、Transformer、世界模型——今年想弄明白的五件事。 |

完整的卡片在这里 → **[huangzhenyang.cn](https://huangzhenyang.cn)**

---

## 网站里住着一只粉红海星

<p align="center">
  <img src="assets/xiaopiaopai.png" alt="粉红海星小小派" width="150">
</p>

它叫 **小小派**，住在我的网站右下角。关于我是谁、在学什么、做过什么项目，都可以问它。

它只负责聊天，不会改网站数据；整个网站每天共享 **10 个问题** 的额度——省着点问，明天还会再见。

**[去找小小派聊两句 →](https://huangzhenyang.cn)**

---

## 代表项目 · CampusOps

> 一个「手动优先」的校园事务工作台：场地预约、跑腿广场，以及常驻在右侧的辅导员小航。

<a href="https://campusops.huangzhenyang.cn"><img src="assets/campusops.png" alt="CampusOps 线上首页：约场地表单、场地空档与右侧的辅导员小航面板。" width="100%"></a>

- **手动操作不用等模型。** 约场地、发跑腿、接单、取消都有直接可点的按钮和表单；小航是帮手，不是门槛。
- **AI 负责起草，人保留决定权。** 小航先查校园手册并给出来源；需要办事时生成预约 / 跑腿草案，用户确认后才写入，提交前重新校验。
- **把整条路走完。** 产品、交互、接口、前后端、部署都是我自己做的：React + TypeScript + Node.js + SQLite，腾讯云 Lighthouse、systemd、Caddy 与 HTTPS。
- **用证据说话。** 22 个脚本化场景与 117 项自动化测试，覆盖歧义、权限、重试、额度与异常流程。

<p align="center">
  <a href="https://campusops.huangzhenyang.cn"><strong>在线体验</strong></a> · <a href="https://github.com/pythonwalden/CampusOps"><strong>查看源码</strong></a>
</p>

<sub>作品使用合成演示数据，非学校官方系统；22 个离线场景使用脚本化 mock 模型，不代表真实模型的准确率。</sub>

---

## 其他开源小项目

都是 AI 辅助开发的小工具；不是每个都调用大模型，但都有真能用的功能和跑过的测试。

| 项目 | 一句话 | 技术 |
| :--- | :--- | :--- |
| [衣柜档案](https://github.com/pythonwalden/wardrobe-ledger) | 学生的衣服管理：记位置、穿着次数和该不该洗。 | Python · SQLite · 桌面 / 浏览器 |
| [写日记 Daybook](https://github.com/pythonwalden/daybook) | 五个问题，把一天的花费和日记一起写好。 | Python · PySide6 · WPS |
| [生日邮局](https://github.com/pythonwalden/birthday-calendar-miniapp) | 记公历、农历与闰月生日；好友扫码申请，同意后互见。 | Taro 4 · React · 微信云开发 |

---

<details>
<summary><strong>我怎么和多个 AI Agent 一起做项目</strong></summary>

<br>

> 多 Agent 协作，不等于把判断外包。

1. **先写契约**：把接口、数据边界、验收标准写下来，不把「感觉差不多」当验收。
2. **再分发**：把前端、后端、测试、审查拆成独立工作包，交给多个 Agent 并并行推进。
3. **跑证据**：类型检查、测试、页面截图、线上请求；不通过就退回重做。
4. **我来收口**：读 diff、查日志、验证数据和权限，哪些留下、哪些退回，由我决定。

这说的是我的开发协作方式，不是说 CampusOps 的产品架构是一个多 Agent 系统。

</details>

---

<p align="center">
  <i>一张张关于我的小卡片，还在慢慢长。</i><br><br>
  <a href="https://huangzhenyang.cn"><strong>huangzhenyang.cn</strong></a> · <a href="mailto:2459889854@qq.com">2459889854@qq.com</a>
</p>
