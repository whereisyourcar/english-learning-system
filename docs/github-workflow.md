# GitHub 保存与同步

## 保存范围

用户指定仓库为 [whereisyourcar/english-learning-system](https://github.com/whereisyourcar/english-learning-system)，2026-12-02检查时可见性为 Public。仓库保存代码、需求、教学规则、参考计划、测评规范、材料目录、数据结构和合成测试样例。

真实个人录音、实际作答与评分、原始教培课件、完整商业题库、含客户信息的素材及数据库备份，采用独立导出备份。这样既保留工程历史，也避免把大量二进制与学习数据混进代码版本。

## 当前状态

2026-12-02已通过GitHub连接器识别账号whereisyourcar，并确认指定仓库具有写入权限。首次导入前仓库为空，默认分支为main。当前环境的GitHub CLI仍未登录，本轮通过GitHub连接器提交文件。

本地准备版本始于提交308e8a990e9aebb216c72bbd8d505670bac576bf。首次导入包含12个项目文件；代码实现、真实作答和教材原件不在本轮文件范围内。

## 同步验收

本地保存、Git提交和GitHub推送是三个步骤。完成同步后记录并核对：

- 仓库URL与可见性；
- 目标分支；
- 本地来源提交编号或文件快照；
- 远端对应分支上的提交编号。

通过Git推送时核对本地与远端提交编号一致。通过GitHub连接器导入时，远端会生成新的提交编号，应核对远端分支指向该提交，并逐文件比对路径、大小和Git blob SHA；来源提交与远端提交分别记录。GitHub文档说明，git push用于把本地分支提交推送到远端。[1]

## 实施流程

1. 使用已连接的GitHub账号，核对上述目标仓库与main分支。
2. 检查仓库现有文件和分支。已有内容先读取并合并，保留远端历史。
3. 检查待提交清单，确认没有真实录音、课程原件、密钥或个人导出包。
4. 提交阶段性文档或代码变化，执行相关验证。
5. 提交至约定分支并验证远端提交；连接器更新分支时核对预期的旧提交，保留已有提交历史。

第一版不配置无人值守的全目录自动推送。后续可按已授权范围，在每次完成一组可验收改动后执行提交与推送。

## 大文件与忽略规则

项目已提供定向忽略目录，不笼统排除所有JSON/CSV/PDF，以免隐藏规范和合法样例。注意忽略规则不会自动移除已跟踪文件。[2]

GitHub常规Git仓库对超过100 MiB的单文件阻止推送，Git LFS用于其他大文件管理方案；本项目首版直接将大课件和录音独立备份即可。[3]

## 依据

[1] https://docs.github.com/en/get-started/using-git/pushing-commits-to-a-remote-repository

[2] https://git-scm.com/docs/gitignore

[3] https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github
