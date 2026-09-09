# 课程表 · 飞牛 fnOS 应用包(FPK)

课程表看板的**飞牛 fnOS 原生应用包**构建仓库。

- 项目源码在 [MRBANKE/class-schedule](https://github.com/MRBANKE/class-schedule)(那里也提供 Docker 部署)
- **本仓库只做 fpk 打包配置**。每次打 tag,GitHub Actions 自动从源码仓库拉最新代码 → 编译前端 → 用 `fnpack` 打成 `.fpk` → 挂到 Release 附件

---

## 用户怎么装

1. 到本仓库 [Releases](https://github.com/MRBANKE/class-schedule-fnos/releases) 下载最新 `class-schedule.fpk`
2. 打开飞牛 fnOS 应用中心 → 右上角 **手动安装** → 选择下载好的 `.fpk` 文件
3. 装好后点桌面 **课程表** 图标 → 首次访问会引导创建管理员账号

**仅建议家庭 / 内网使用**:课表和备忘的写接口不校验登录,这是刻意的设计(和 Docker 版一致)。

## 目录结构

```
class-schedule-fnos/
├── .github/workflows/fpk.yml   构建流水线:从源码仓库拉代码打成 .fpk
└── fpk/                        FPK 打包骨架(fnpack build 的输入)
    ├── manifest                应用元信息(端口 21873,依赖 nodejs_v22)
    ├── ICON.PNG / ICON_256.PNG 图标
    ├── app/ui/{config,images/} 桌面入口 + 图标
    ├── app/server/             (不入库)构建时填入 server/*.mjs + dist/
    ├── cmd/main                启停 + 状态,跑 node server/index.mjs
    ├── cmd/{install,upgrade,uninstall,config}_{init,callback}
    ├── config/privilege        应用以专用 class_schedule 用户运行
    ├── config/resource         (空,数据存在 @appdata 自动保留)
    └── wizard/install          安装向导欢迎页
```

## 想自己发一版怎么做

**A. 用 Actions 自动打(推荐)**

在本仓库右上角 **Releases → Draft a new release** → 打个 tag(如 `v1.0.0`) → Publish。约 3–5 分钟后 Release 附件里就出现 `class-schedule.fpk` 了。

**手动触发**(不想打 tag 只想测):Actions 页 → **Build and Publish FPK** → **Run workflow** → 可选填源码分支/tag。

**B. 本地打**

```bash
git clone https://github.com/MRBANKE/class-schedule-fnos.git
cd class-schedule-fnos

# 1. 下载 fnpack
curl -L -o fnpack https://static2.fnnas.com/fnpack/fnpack-1.2.3-linux-amd64
chmod +x fnpack

# 2. 拉源码构建前端
git clone https://github.com/MRBANKE/class-schedule.git source
cd source && npm ci && npm run build && cd ..

# 3. 把源码放进 fpk 骨架
mkdir -p fpk/app/server
cp -r source/server fpk/app/server/server
cp -r source/dist   fpk/app/server/dist

# 4. 打包
./fnpack build --directory fpk
# 产出 fpk/class-schedule.fpk
```

## 数据保存位置

- 全部数据(课表 / 备忘 / 附件 / 头像 / 管理员账号)在 `$TRIM_PKGVAR`
- 飞牛会把它 symlink 到 `/vol{n}/@appdata/class-schedule/`
- **卸载时保留**;备份就是拷贝 `@appdata/class-schedule/` 整个目录

## License

[MIT](LICENSE) © 2026 MRBANKE

源码许可协议见 [MRBANKE/class-schedule](https://github.com/MRBANKE/class-schedule/blob/main/LICENSE)。
