<a href="https://huangzhenyang.cn/"><picture><source media="(max-width: 640px)" srcset="assets/profile-mobile.png"><img src="assets/profile.png" width="100%" alt="黄震阳 Walden · 哈尔滨工业大学计算机技术硕士在读"></picture></a>

我在哈尔滨工业大学读计算机技术硕士，本科毕业于郑州大学。主要做大模型应用和桌面软件，最近在优化模拟面试中的追问延迟和评分调度。

[个人主页](https://huangzhenyang.cn/)　·　[实习经历](https://huangzhenyang.cn/#internships)　·　[2459889854@qq.com](mailto:2459889854@qq.com)

## 近期工作

### [考研复试模拟](https://hit.huangzhenyang.cn/)　·　多院系面试流程与模型调度

复试流程从哈工大计算学部的四轮面试扩展到 40 所学校的 59 套参考配置。各院系可以分别设置自述、抽题、PPT 汇报和问答的顺序、时长与分值。转写在服务器本地完成，评分任务按账号和场次保存，失败时只重试缺失的部分。

一次线上测试里，两道追问各等了约 13 秒。日志显示，其中 10 秒花在等待主模型超时。我把模型的开场和追问耗时分开统计，连续超时后让同源备用模型优先处理后续请求。

两版各跑 7 场真实模型测试，每版 18 次追问。追问平均耗时从 **4.35 秒降到 3.23 秒**，开场平均耗时从 4.75 秒升到 4.92 秒。[测试条件与完整对照](https://huangzhenyang.cn/#latency)

### [CampusOps](https://github.com/pythonwalden/CampusOps)　·　对话助手的写入权限

校园场地预约和跑腿订单可以通过普通表单完成。对话助手可以查手册、起草操作，但不能直接提交。用户确认后，服务端重新校验请求，在 SQLite 事务里执行整批操作。对同一批次的重复确认直接返回已有回执。 [确认逻辑](https://github.com/pythonwalden/CampusOps/blob/main/server/guard/confirm.ts)

## 项目目录

### 面试与答辩

- **考研复试模拟** · HIT Interview　[体验](https://hit.huangzhenyang.cn/) · [介绍](https://huangzhenyang.cn/#ai-practice)<br>
  院系流程编排、语音作答和分项补评。
- **研辩室** · DefenseRoom　[体验](https://defense.huangzhenyang.cn/) · [介绍](https://huangzhenyang.cn/#defense)<br>
  主席调度发言，模拟委员结合材料与问答记录独立评议。

### 校园与学习

- **校园事务工作台** · CampusOps　[体验](https://campusops.huangzhenyang.cn/) · [源码](https://github.com/pythonwalden/CampusOps)<br>
  校园场地预约、跑腿订单和手册检索。
- **学进度** · BiliProgress　[测试版 APK](https://github.com/pythonwalden/biliprogress/releases/latest) · [源码](https://github.com/pythonwalden/biliprogress)<br>
  把分集播放位置换算为整门课的时间轴进度。

### 图形与可视化

- **卧室光照实验室** · Room Light Lab　[体验](https://room.huangzhenyang.cn/) · [源码](https://github.com/pythonwalden/room-light-lab)<br>
  Blender 分层渲染与 NumPy 合成，两个机位分别对照 96 种光照。
- **回声矩阵** · Attention Echo　[源码](https://github.com/pythonwalden/attention-echo) · [预览](https://github.com/pythonwalden/attention-echo/blob/main/preview.png)<br>
  从 BERT Tiny 预训练权重计算两层注意力矩阵，对比同一句英文的词元关系。
- **星海手札** · Stella Atlas　[源码](https://github.com/pythonwalden/stella-atlas) · [预览](https://github.com/pythonwalden/stella-atlas/blob/main/preview.png)<br>
  按日期计算近似月相，用球面法向绘制明暗分界。
- **极光片头** · Aurora Intro　[源码](https://github.com/pythonwalden/aurora-intro) · [预览](https://github.com/pythonwalden/aurora-intro/blob/main/preview.png)<br>
  用动态透明遮罩衔接视频与实时桌面。

### 系统与桌面

- **桌面监控条** · SystemPanel　[源码](https://github.com/pythonwalden/SystemPanel)<br>
  Windows 硬件监控和兼容拯救者机型的风扇控制。
- **星轨面板** · Orbit Widgets　[源码](https://github.com/pythonwalden/orbit-widgets) · [预览](https://github.com/pythonwalden/orbit-widgets/blob/main/preview.png)<br>
  原生 Android 时钟、天气、设备状态、双历月历和铭牌组件。
- **花灯图标工具** · Lantern Icon Kit　[源码](https://github.com/pythonwalden/lantern-icon-kit) · [预览](https://github.com/pythonwalden/lantern-icon-kit/blob/main/preview.png)<br>
  校验图标与包名映射，生成 HWT 图标实验包。

### 个人记录

- **写日记** · Daybook　[源码](https://github.com/pythonwalden/daybook)<br>
  从一份记录生成 WPS 账单和按日期归档的文本日记。
- **衣橱档案** · Wardrobe Ledger　[源码](https://github.com/pythonwalden/wardrobe-ledger)<br>
  桌面和网页共用 SQLite，管理照片、位置和穿洗状态。
- **生日邮局** · Birthday Post　[源码](https://github.com/pythonwalden/birthday-calendar-miniapp)<br>
  微信好友双向授权，按年份换算农历生日并处理闰月。
