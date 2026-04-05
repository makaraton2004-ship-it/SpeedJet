# 快速开始 — 3 分钟拿到 APK

## 方法一：GitHub Actions 自动编译（推荐，无需本地环境）

1. **注册 GitHub** (如果没有): https://github.com
2. **创建新仓库**: https://github.com/new → 名字随便取 → 选 Private
3. **上传代码**:
```bash
cd speedjet-android
git init
git add .
git commit -m "init"
git remote add origin https://github.com/你的用户名/你的仓库名.git
git push -u origin main
```
4. **等 10-15 分钟**, 去仓库页面 → Actions 选项卡 → 点击运行中的 workflow
5. **下载 APK**: workflow 完成后，点击底部 Artifacts → 下载 SpeedJet-debug.zip

## 方法二：本地一键编译

```bash
cd speedjet-android
# 把 sing-box-testing.zip 放到项目目录下
cp /path/to/sing-box-testing.zip .
bash scripts/build_all.sh
```

## 方法三：手动分步编译

见 README.md
