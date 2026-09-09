# 课程表看板 · 飞牛 fnOS FPK 包

面向[飞牛 NAS](https://www.fnnas.com/)用户的 Native 应用打包,和 Docker 版共用同一份源码,只是分发方式不同。

## 用户怎么装

1. 到本仓库 [Releases](https://github.com/MRBANKE/class-schedule/releases) 下载最新的 `class-schedule.fpk`
2. 打开飞牛 fnOS 应用中心 → 右上角「手动安装」 → 选择 `.fpk` 文件
3. 装好后点桌面「课程表」图标 → 首次访问建管理员

**仅建议家庭 / 内网使用**:课表和备忘的写接口不校验登录,这是与 Docker 版一致的刻意设计。

## 目录说明

```
fpk/
├── manifest                # 应用元信息(名称、版本、依赖 nodejs_v22 等)
├── ICON.PNG                # 64×64 应用图标
├── ICON_256.PNG            # 256×256 应用图标
├── app/
│   ├── ui/
│   │   ├── config          # 桌面入口:点图标打开 iframe→ http://.../21873
│   │   └── images/         # 桌面入口图标(64/256)
│   └── server/             # 构建时填入:server/*.mjs + dist/(不入库)
├── cmd/
│   ├── main                # 启停 + 状态(node server/index.mjs)
│   └── {install,upgrade,uninstall,config}_{init,callback}
├── config/
│   ├── privilege           # 应用以 class_schedule 用户运行
│   └── resource            # (空)
├── wizard/
│   └── install             # 安装向导欢迎页
└── README.md
```

## 数据保存在哪

- 全部数据(课表 / 备忘 / 附件 / 头像 / 管理员账号)保存在 `$TRIM_PKGVAR`
- 该目录会被飞牛 symlink 到 `/vol{n}/@appdata/class-schedule/`,**卸载时保留**
- 备份就是拷贝 `@appdata/class-schedule/` 整个目录

## 本地打包(可选)

如果不想等 GitHub Actions 自动发,你也可以本地打:

```bash
# 1. 下载 fnpack
curl -L -o fnpack https://static2.fnnas.com/fnpack/fnpack-1.2.3-linux-amd64
chmod +x fnpack

# 2. 构建前端
cd .. && npm ci && npm run build && cd fpk

# 3. 把 server/ 和 dist/ 复制进 app/server/
mkdir -p app/server
cp -r ../server app/server/server
cp -r ../dist app/server/dist

# 4. 打包
../fnpack build --directory .
# 产出 class-schedule.fpk
```

## 服务器如何和飞牛集成

我们的 Node 后端本来就是环境变量驱动、零 npm 运行时依赖,`cmd/main` 只是设几个环境变量再跑 `node server/index.mjs`:

| 环境变量 | 值 | 用途 |
| --- | --- | --- |
| `PATH` | `+/var/apps/nodejs_v22/target/bin` | 使用飞牛系统提供的 Node.js 22 |
| `PORT` | `21873`(来自 `$TRIM_SERVICE_PORT`) | HTTP 监听端口 |
| `DATA_DIR` | `$TRIM_PKGVAR` | 数据落盘位置 |
| `STATIC_DIR` | `$TRIM_APPDEST/server/dist` | 前端静态资源 |

**不改后端一行代码**,和 Docker 版是同一套。

## 版本

由 `.github/workflows/fpk.yml` 在打 tag 时自动把 tag 版本号写进 `manifest` 里。
