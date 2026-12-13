# 斗罗纪元·四时长卷

Douluo Eras · The Long Scroll of the Four Seasons

当前版本 **v3.0.2**

[角色卡 PNG](https://raw.githubusercontent.com/kwer615/Douluo-Eras-The-Long-Scroll-of-Four-Seasons/main/downloads/%E6%96%97%E7%BD%97%E7%BA%AA%E5%85%83%C2%B7%E5%9B%9B%E6%97%B6%E9%95%BF%E5%8D%B7%20v3.0.2.png) · [配套预设 JSON](https://raw.githubusercontent.com/kwer615/Douluo-Eras-The-Long-Scroll-of-Four-Seasons/main/downloads/k%E5%96%B5%E4%B9%8B%E7%A5%9Ev3.0.2.json) · [安装和迁移](./MIGRATION.md) · [更新日志](./CHANGELOG.md)

支持本仓库的公开版 3.0 和 3.0.1 可在状态栏原地更新。进入角色后显示升级后的版本，保留原有存档、预设和世界书绑定。首次安装请分别下载上面的两个文件。

从 2.9 或更早、无法识别本仓库的 3.0 升级，请先备份，再按迁移说明手动换卡一次。

启用酒馆助手和卡内脚本后，打开卡会自动检查更新，停留在卡里也会定期检查。更新完成后按提示刷新一次。

新版直接从 GitHub 检查和下载更新。如果主入口超时、返回过期清单或文件校验失败，会自动改用 GitHub 仓库接口。

热更新会在当前浏览器保留最近一次更新前的备份。预设按换行分段合并，没冲突的内容直接更新。双方改到同一处，先保留玩家内容，古月娜会提醒一次。可在同一浏览器的更新中心打开「待处理冲突」逐项选择。缺少旧版对照的改动会跳过。

## 本次更新

- 从原文逐轮重建记忆和状态栏，每轮一次调用，全部完成后替换旧结果。锁定项和手写补记保留。
- 统一角色卡、默认聊天标题、世界书和预设的版本显示，保留原有存档与绑定。
- 修复逐轮总结与整段摘要、开局记录和自动章节重复带入前情的问题。
