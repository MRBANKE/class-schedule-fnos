# 传法说明(建完新仓库后照做)

## 1. 在 GitHub 建新仓库

1. 右上角 `+` → **New repository**
2. **Repository name**: `class-schedule-fnos`
3. Description(可选):`飞牛 fnOS 应用包(FPK)构建仓库,源码见 MRBANKE/class-schedule`
4. **Public** ✅
5. **不勾** Add README / .gitignore / LICENSE(zip 里都有了,勾了会冲突)
6. **Create repository**

新仓库地址会是:https://github.com/MRBANKE/class-schedule-fnos

## 2. 上传本 zip 的内容

**推荐用 github.dev(不用装软件)**:

1. 打开 https://github.com/MRBANKE/class-schedule-fnos
2. 按键盘 **`.` 键** → 网页 VSCode
3. **解压本 zip**,把里面的**所有内容**(不是文件夹本身,是里面的 `fpk/`、`.github/`、`README.md`、`LICENSE`、`.gitignore`)拖到左侧 Explorer
4. 左侧 Source Control(Ctrl+Shift+G)→ 写 commit message `Initial commit` → 打勾 Commit → Sync Changes

**或用网页 UI 分批传**(如果 github.dev 有问题):

- 网页 `Add file → Upload files` → 拖 `fpk/` 文件夹 → Commit
- 再次 Upload files → 拖 `.github/` 文件夹 → Commit
- 单独创建 `README.md`、`LICENSE`、`.gitignore`(可以直接粘贴内容:Add file → Create new file)

## 3. 打第一个 tag 触发自动打包

回本仓库首页 → 右侧 Releases → **Draft a new release**:

- Choose a tag → 输入 `v1.0.0` → Create new tag
- Release title:`v1.0.0`
- 描述:`首次发布,源码来自 MRBANKE/class-schedule@main`
- 底部绿色 **Publish release**

## 4. 看构建

顶部 Actions → 会有一个正在跑的 workflow(Build and Publish FPK)。

预计 **3–5 分钟**完成。跑完:
- 图标变绿 ✓
- 回 Releases → v1.0.0 页面往下滚,能看到 **Assets** 里多了一个 `class-schedule.fpk` 附件

飞牛用户 → 下载这个附件 → 应用中心「手动安装」搞定。
