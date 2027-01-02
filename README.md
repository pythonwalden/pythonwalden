<a href="https://huangzhenyang.cn/"><picture><source media="(max-width: 640px)" srcset="assets/profile-mobile.png"><img src="assets/profile.png" width="100%" alt="黄震阳 Walden · 多智能体协作下的面试模拟"></picture></a>

我在哈尔滨工业大学攻读计算机技术硕士，本科毕业于郑州大学。

近期研究**多智能体协作下的面试模拟**。我关注一个具体问题：多位考官需要共享哪些信息，才能接续追问，同时保留各自的评判依据？

[个人主页](https://huangzhenyang.cn/)　·　[实习经历](https://huangzhenyang.cn/#internships)　·　[2459889854@qq.com](mailto:2459889854@qq.com)

## 研究项目

| [考研复试模拟](https://hit.huangzhenyang.cn/) · 双考官追问 | [研辩室](https://defense.huangzhenyang.cn/) · 委员会评议 |
| --- | --- |
| [![复试模拟平台](assets/interview-school.png)](https://hit.huangzhenyang.cn/) | [![答辩设置](assets/defense-setup.png)](https://defense.huangzhenyang.cn/) |
| 在哈工大计算学部的四轮模拟中，两位考官读取本轮问答，轮流提问。每轮结束后各自提交分数与评语，系统对有效分数取平均。 | 在硕士答辩模拟中，主席结合汇报材料和问答记录安排发言。四位委员分别表决，系统按规则计票，主席归纳分歧与修改建议。 |
| [体验](https://hit.huangzhenyang.cn/) · [介绍](https://huangzhenyang.cn/#ai-practice) | [体验](https://defense.huangzhenyang.cn/) · [介绍](https://huangzhenyang.cn/#defense) |

两套系统都把发言顺序和结果汇总分开处理。考官可以使用同一个底层模型，独立评分指各席位分别提交判断，不能据此假定评分在统计上相互独立。

<details>
<summary><b>工程记录</b>　追问延迟与评分恢复</summary>

我把开场和追问的耗时分开统计，主模型连续超时后，优先让同一服务商的备用模型处理后续请求。评分按场次和席位保存，超时后只补评缺失的席位。

两版各跑了 7 场模拟面试，每版包含 18 次真实模型追问。追问平均耗时从 4.35 秒降至 3.23 秒，开场平均耗时从 4.75 秒升至 4.92 秒。这组测试只衡量响应时间。[查看测试条件](https://huangzhenyang.cn/#latency)

</details>

## 开源项目

### [PadBridge · Android 平板上的 Codex 会话客户端](https://github.com/pythonwalden/padbridge)

一个在小米平板上使用的个人项目。我用 Java 和 Node.js 把平板接到 Windows 上已有的 Codex 会话。在电脑旁可用局域网或蓝牙直连，离开后可选加密中转。断线后，平板先核对消息回执，文件从电脑确认的位置续传。文件引用只显示文件名，复制时省去电脑目录。平板可在桥接任务中插话或中断，直接点选普通问题，对应用重启单独确认。界面可切换 [12 套配色](https://github.com/pythonwalden/padbridge/blob/main/docs/themes.png)，雪霁和星轨分别用雪花、卫星作为发送图标。

[![PadBridge 平板端实界面，使用骑行记录演示数据](assets/padbridge.png)](https://github.com/pythonwalden/padbridge)

判断任务是否还在跑时，我会按轮次核对中断记录，避免把短暂的同步异常显示为任务停止。一次长对话里，图片把任务开始标记挤出了 16 MiB 的读取窗口。我改成首次回溯定位、后续增量检查，并用万轮模拟历史检查翻页顺序。连续切换 500 次轮次，验证旧的停止和插话请求不会误投。

[工程拆解](https://github.com/pythonwalden/padbridge/blob/main/docs/engineering.md) · [本地构建](https://github.com/pythonwalden/padbridge#安装) · [界面预览](https://huangzhenyang.cn/#padbridge)

### 其他开源项目

[CampusOps](https://github.com/pythonwalden/CampusOps) 专门处理对话助手的写入权限。助手起草场地预约或跑腿订单，用户确认后，服务端重新校验并在同一事务内提交。重复确认返回已有回执。个人主页上的小小派也使用这套后端，问答额度单独计算，模型超时后自动切换备用号池。[查看确认逻辑](https://github.com/pythonwalden/CampusOps/blob/main/server/guard/confirm.ts)

| 项目 | 实现要点 | 链接 |
| --- | --- | --- |
| **校园事务工作台**<br>CampusOps | 校园场地预约、跑腿订单和手册检索。 | [体验](https://campusops.huangzhenyang.cn/) · [源码](https://github.com/pythonwalden/CampusOps) |
| **项目助手**<br>Project Dock | 在 DeepSeek Harness 中查看 SSH 回显、连接网页并部署。推送前自动标注新增、修改和删除的文件。 | [源码](https://github.com/pythonwalden/dsh-project-dock) · [教程](https://github.com/pythonwalden/dsh-project-dock/blob/main/docs/guide.md) |
| **简页**<br>Jianli Paper | 实时预览 A4 简历，智能分页并导出 PDF。25 个本地 MCP 工具支持按岗位编辑主简历、逐页预览，与网页和 CLI 共用 JSON 和 PDF。 | [体验](https://huangzhenyang.cn/resume/) · [介绍](https://huangzhenyang.cn/#jianli) · [源码](https://github.com/pythonwalden/jianli-paper) |
| **求职工作流**<br>JobPilot | 把岗位要求对照项目证据，接入简页 MCP 定制简历。按公司查重，凭回执归档，再用 IMAP 跟进。附离线示例。 | [流程](https://github.com/pythonwalden/jobpilot/blob/main/docs/workflow.md)<br>[工具](https://github.com/pythonwalden/jobpilot/blob/main/docs/tools.md)<br>[源码](https://github.com/pythonwalden/jobpilot) |
| **星伴**<br>StarEdge | 按天气与日照绘制 Edge 新标签页，支持书签导入、个人配置迁移和可还原的标签色条。Windows 提供安装脚本。 | [体验](https://huangzhenyang.cn/staredge/) · [下载](https://github.com/pythonwalden/staredge/releases/latest/download/StarEdge.zip) · [源码](https://github.com/pythonwalden/staredge) |
| **学进度**<br>BiliProgress | 跟随 B 站显示整门课的播放进度，切出时自动隐藏。 | [APK](https://github.com/pythonwalden/biliprogress/releases/latest)<br>[源码](https://github.com/pythonwalden/biliprogress) |
| **时隙**<br>DayEdge | 三段自习独立计时。Windows 靠左，支持登录自启和鼠标穿透。Android 靠右。 | [Windows](https://github.com/pythonwalden/dayedge/releases/latest/download/DayEdge.exe) · [APK](https://github.com/pythonwalden/dayedge/releases/latest/download/DayEdge.apk)<br>[源码](https://github.com/pythonwalden/dayedge) |
| **左屿**<br>LeftDock | Windows 贴边侧栏，支持分类搜索。三色图标直达此电脑、桌面和回收站。 | [Windows](https://github.com/pythonwalden/leftdock/releases/latest/download/LeftDock.exe)<br>[源码](https://github.com/pythonwalden/leftdock) |
| **卧室光照实验室**<br>Room Light Lab | Blender 参数化建模五支球拍，NumPy 合成 96 种双机位光照。 | [体验](https://room.huangzhenyang.cn/) · [图集](https://github.com/pythonwalden/room-light-lab#洞洞板上的五支球拍)<br>[源码](https://github.com/pythonwalden/room-light-lab) |
| **回声矩阵**<br>Attention Echo | 从 BERT Tiny 预训练权重计算两层注意力矩阵，对比同一句英文的词元关系。 | [源码](https://github.com/pythonwalden/attention-echo) · [预览](https://github.com/pythonwalden/attention-echo/blob/main/preview.png) |
| **星海手札**<br>Stella Atlas | 按日期计算近似月相，用球面法向绘制明暗分界。 | [源码](https://github.com/pythonwalden/stella-atlas) · [预览](https://github.com/pythonwalden/stella-atlas/blob/main/preview.png) |
| **极光片头**<br>Aurora Intro | 用动态透明遮罩衔接视频与实时桌面。 | [源码](https://github.com/pythonwalden/aurora-intro) · [预览](https://github.com/pythonwalden/aurora-intro/blob/main/preview.png) |
| **桌面监控条**<br>SystemPanel | Windows 硬件监控和兼容拯救者机型的风扇控制。 | [源码](https://github.com/pythonwalden/SystemPanel) |
| **星轨面板**<br>Orbit Widgets | 原生 Android 时钟、天气、设备状态、双历月历和铭牌组件。 | [源码](https://github.com/pythonwalden/orbit-widgets) · [预览](https://github.com/pythonwalden/orbit-widgets/blob/main/preview.png) |
| **花灯图标工具**<br>Lantern Icon Kit | 校验图标与包名映射，生成 HWT 图标实验包。 | [源码](https://github.com/pythonwalden/lantern-icon-kit) · [预览](https://github.com/pythonwalden/lantern-icon-kit/blob/main/preview.png) |
| **写日记**<br>Daybook | 从一份记录生成 WPS 账单和按日期归档的文本日记。 | [源码](https://github.com/pythonwalden/daybook) |
| **衣橱档案**<br>Wardrobe Ledger | 桌面和网页共用 SQLite，管理照片、位置和穿洗状态。 | [源码](https://github.com/pythonwalden/wardrobe-ledger) |
| **生日邮局**<br>Birthday Post | 微信好友双向授权，按年份换算农历生日并处理闰月。 | [源码](https://github.com/pythonwalden/birthday-calendar-miniapp) |
