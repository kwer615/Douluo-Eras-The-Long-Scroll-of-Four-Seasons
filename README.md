# 斗罗纪元·四时长卷

Douluo Eras · The Long Scroll of the Four Seasons

当前版本 **v3.1**

[角色卡 PNG](https://raw.githubusercontent.com/kwer615/Douluo-Eras-The-Long-Scroll-of-Four-Seasons/main/downloads/%E6%96%97%E7%BD%97%E7%BA%AA%E5%85%83%C2%B7%E5%9B%9B%E6%97%B6%E9%95%BF%E5%8D%B7%20v3.1.png) · [配套预设 JSON](https://raw.githubusercontent.com/kwer615/Douluo-Eras-The-Long-Scroll-of-Four-Seasons/main/downloads/k%E5%96%B5%E4%B9%8B%E7%A5%9Ev3.1.json) · [安装和迁移](./MIGRATION.md) · [更新日志](./CHANGELOG.md)

支持本仓库的公开版 3.0 至 3.0.4 可在状态栏原地更新。进入角色后显示升级后的版本，保留原有存档、预设和世界书绑定。首次安装请分别下载上面的两个文件。

从 2.9 或更早、无法识别本仓库的 3.0 升级，请先备份，再按迁移说明手动换卡一次。

启用酒馆助手和卡内脚本后，打开卡会自动检查更新，停留在卡里也会定期检查。更新完成后按提示刷新一次。

新版直接从 GitHub 检查和下载更新。如果主入口超时、返回过期清单或文件校验失败，会自动改用 GitHub 仓库接口。

热更新会在当前浏览器保留最近一次更新前的备份。预设按换行分段合并，没冲突的内容直接更新。双方改到同一处，先保留玩家内容，古月娜会提醒一次。可在同一浏览器的更新中心打开「待处理冲突」逐项选择。缺少旧版对照的改动会跳过。

## 本次更新

- 人物、通讯和背包改为按屏幕范围加载，减少长列表打开和切换时的停顿。
- 新增状态快照压缩，大块数据支持后台处理。沿用旧存档，保留锁定、手动修改和历史记忆。
- 相同的记忆检索文本可复用分词结果，切换存档后清理缓存。
- 兼容 3.0 系列热更新，卡、预设与世界书显示版本同步到 3.1。
