# 团队协作指南

## 日常更新
- 小的文档调整可以在 GitHub 网页打开文件，点击铅笔图标编辑并提交。
- 新功能、硬件改版或实验算法先创建分支，如 `feature/adc-capture`、`experiment/material-test-01`。
- 提交说明尽量清晰，例如 `docs: 更新实验记录`、`firmware: 验证ADC采样`。
- 完成后发起 Pull Request，说明改了什么、验证了什么、还存在哪些问题，经讨论再合并到 main。

## 邀请协作者
仓库所有者可在 GitHub 的 Settings → Collaborators（或 Collaborators and teams）中添加已确认的 GitHub 用户名。邀请被对方接受后才可以共同维护。不要把账号密码或令牌发给别人。

## 实验资料
- 文件名采用 YYYY-MM-DD_实验编号_内容_版本，示例：2027-01-15_EXP-001_压力响应_v01.csv（示例日期，非真实实验）。
- 原始记录只新增、不覆盖；发现错误时新增校正版本，记录原因。
- 数据或照片若含可识别个人信息，先脱敏并确认分享范围。
- 大文件不要直接提交；可按团队共识使用 Git LFS 或校方授权存储，并在仓库登记链接、版本和校验值。

## 本地同步（仓库建立后）
```bash
git pull --ff-only
git status
# 编辑完成后：
git add README.md
git commit -m "docs: 更新项目说明"
git push
```
提交前查看 `git status`，仅添加计划共享的文件。