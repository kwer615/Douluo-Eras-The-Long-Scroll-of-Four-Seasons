# 斗罗纪元·四时长卷

Douluo Eras · The Long Scroll of the Four Seasons

当前版本 **v3.0.1**

[角色卡 PNG](https://raw.githubusercontent.com/kwer615/Douluo-Eras-The-Long-Scroll-of-Four-Seasons/main/downloads/%E6%96%97%E7%BD%97%E7%BA%AA%E5%85%83%C2%B7%E5%9B%9B%E6%97%B6%E9%95%BF%E5%8D%B7%20v3.0.1.png) · [配套预设 JSON](https://raw.githubusercontent.com/kwer615/Douluo-Eras-The-Long-Scroll-of-Four-Seasons/main/downloads/k%E5%96%B5%E4%B9%8B%E7%A5%9Ev3.0.1.json) · [安装和迁移](./MIGRATION.md) · [更新日志](./CHANGELOG.md)

已安装支持本仓库热更新的公开版 3.0，可在状态栏直接更新。原有角色和预设名称保持不变。首次安装请分别下载上面的两个文件。

从 2.9 或更早、无法识别本仓库的 3.0 升级，请先备份，再按迁移说明手动换卡一次。

启用酒馆助手和卡内脚本后，打开卡会自动检查更新，停留在卡里也会定期检查。更新完成后按提示刷新一次。

新版直接从 GitHub 检查和下载更新。如果主入口超时、返回过期清单或文件校验失败，会自动改用 GitHub 仓库接口。

热更新会在当前浏览器保留最近一次更新前的备份。预设按换行分段合并，没冲突的内容直接更新。双方改到同一处，先保留玩家内容，古月娜会提醒一次。可在同一浏览器的更新中心打开「待处理冲突」逐项选择。缺少旧版对照的改动会跳过。

## 本次更新

- 预设按段落合并，冲突先保留玩家内容，古月娜提醒后可在更新中心处理。
- 修复存档检查点击无反馈，展示占用统计和可整理空间。
- 指定楼层先统计完整对话轮数，再逐轮总结，一问一答调用一次。历史轮次只补记忆。
- 调整状态栏副模型请求，兼容 DeepSeek 官方接口和 GGGateway 的聊天补全接口。
- 修复手机端古月娜面板白边、小人消失和屏幕可用高度变化后的定位。
- 校正剧情日期与跨条目衔接。剧情优先沿当前事件推进，保留玩家带来的变化。
