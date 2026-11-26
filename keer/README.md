# Capybara React Project
## 开始

```shell
pnpm install
pnpm web:dev
```
## Git

推送本地分支
```shell
git switch keer
git push -u origin keer
git branch -vv
git push
```

同步上游分支
```shell
# 1. 将上有项目的Git地址替换为实际 URL
git remote add upstream git@github.com:yilecoding/fastapi-react-admin

# 2. 从上游仓库（项目A）拉取最新数据
git fetch upstream

# 3. 切换到你的本地主分支（假设是 main）
git checkout main

# 4. 将上游的 main 分支合并到你的本地 main
git merge upstream/main

# 5. 推送到你的远程仓库
git push origin main
```

强制重置：如果你只是想让自己 Fork 的 main 分支和上游完全一致（丢弃 Fork 里的历史差异），最直接的方式是强制重置：
```bash
git fetch upstream
git checkout main
git reset --hard upstream/main
git push origin main --force
```
