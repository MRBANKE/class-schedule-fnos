# 课程表看板 · 飞牛 fnOS FPK 包

面向[飞牛 NAS](https://www.fnnas.com/)用户的 Native 应用打包,和 Docker 版共用同一份源码,只是分发方式不同。

## 用户怎么装

1. 到本仓库 [Releases](https://github.com/MRBANKE/class-schedule/releases) 下载最新的 `class-schedule.fpk`
2. 打开飞牛 fnOS 应用中心 → 右上角「手动安装」 → 选择 `.fpk` 文件(安装向导里可改服务端口,默认 21873)
3. 装好后桌面出现两个图标:「课程表」(输入学生 ID 看课表)和「课程表管理」(超管后台,仅飞牛管理员可见);首次访问引导建管理员

桌面图标走的是**飞牛统一网关**(`/app/class-schedule` → 应用目录下的 `app.sock`),所以从主页打开不依赖端口号、也不会有 https 页面里嵌 http iframe 的空白问题;代价是这条通道要求浏览器已登录飞牛账号。想免登录直接访问(看板常亮、微信分享、PWA)就用向导里填的端口走 `http://NAS-IP:端口/`。

输入过一次学生 ID 后本机会记住(常驻):下次打开图标直进该学生页,不用重输;学生页头部的「切换」按钮可以清掉它。记忆只存在该浏览器的 localStorage 里、不上报服务器,所以家里每台设备可以各自常驻自己看的孩子;记住的 ID 若已被删除会自动回落输入页。

**仅建议家庭 / 内网使用**:课表和备忘的写接口不校验登录,这是与 Docker 版一致的刻意设计。

## 目录说明

```
fpk/
├── manifest                # 应用元信息(名称、版本、依赖 nodejs_v22 等)
├── ICON.PNG                # 64×64 应用图标
├── ICON_256.PNG            # 256×256 应用图标
├── app/
│   ├── ui/
│   │   ├── config          # 桌面入口 ×2:「课程表」(/app/class-schedule)与
│   │   │                   # 「课程表管理」(/app/class-schedule/superadmin),都走网关 socket
│   │   └── images/         # 桌面入口图标(64/128/192/256/512)
│   └── server/             # 构建时填入:server/*.mjs + dist/(不入库)
├── cmd/
│   ├── main                # 启停 + 状态(node server/index.mjs)
│   └── {install,upgrade,uninstall,config}_{init,callback}
├── config/
│   ├── privilege           # 应用以 class_schedule 用户运行
│   └── resource            # (空)
├── wizard/
│   ├── install             # 安装向导:欢迎页 + 服务端口输入(默认 21873)
│   └── config              # 应用设置里改端口(同一个 wizard_port 字段)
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

Node 后端是环境变量驱动、零 npm 运行时依赖,`cmd/main` 设几个环境变量再跑 `node server/index.mjs`:

| 环境变量 | 值 | 用途 |
| --- | --- | --- |
| `PATH` | `+/var/apps/nodejs_v22/target/bin` | 使用飞牛系统提供的 Node.js 22 |
| `PORT` | `$TRIM_SERVICE_PORT`(安装向导填的端口,默认 21873) | TCP 监听端口(直连 / 看板 / 分享) |
| `DATA_DIR` | `$TRIM_PKGVAR` | 数据落盘位置 |
| `STATIC_DIR` | `$TRIM_APPDEST/server/dist` | 前端静态资源 |
| `TRIM_GATEWAY_PREFIX` | `/app/class-schedule` | 统一网关前缀:剥掉前缀再走同一套路由,并注入 `window.__TRIM_MOUNT__` 给前端拼相对资源 |
| `TRIM_GATEWAY_SOCKET` | `$TRIM_APPDEST/app.sock` | 网关监听的 Unix socket,和 TCP 端口共用同一个请求处理器 |

后端同时监听 **TCP 端口 + Unix socket** 两条通道,一套代码两种部署:

- 本地 / Docker:不设 `TRIM_GATEWAY_SOCKET`,只监听端口,行为完全不变
- fnOS:两条都监听。网关只转发 `/app/class-schedule/*`,所以前端资源、API、manifest、图标链接全部按前缀走;`cmd/main` 在 stop 时会清掉残留的 `app.sock`

同源校验优先看 `X-Forwarded-Host`(网关会带),因此经网关的写请求不会被误拦。

网关地址不带结尾斜杠时(桌面入口和手敲地址都是这样),服务会 302 到带斜杠的版本:`index.html` 里的资源是 `./assets/...` 相对路径,浏览器拿不带斜杠的前缀当"文件"解析会少一级目录、直接 404 白屏。

## 签名(上架 / 开发者中心上传必须)

飞牛开发者中心上传强制校验签名,本地打签名包要用 fnpack 1.3.x + 开发者证书:

```bash
# 证书用 fnpack cert import 导入一次即可(默认读 ~/Library/Application Support/fnpack/certificates/)
chmod 755 cmd/* wizard/*          # 生命周期脚本必须 755
fnpack build -d .                 # 产出 class-schedule.fpk(已签名)
```

**签名包必须直接用 fnpack 的原始产物,不要 repack**:fnpack 1.3.4 的顶层文件白名单不含 `ui/`,手工往里加东西再压会让 `META-INF/checksums.json` 与实际内容对不上,安装时报校验失败。

**manifest 的 `desc` / `changelog` 值里不要出现 ASCII 分号 `;`**:fnpack 1.3.4 会在第一个 `;` 处截断值(实测 380 字符处截断,把 `;` 换成 `,` 后又会在下一个 `;` 处截),功能页文案会被悄悄砍掉后半截。分隔符一律用 `,` 或全角 `；`,打包后要解包核对 `desc` 是否以预期结尾。

## 版本

由 `.github/workflows/fpk.yml` 在打 tag 时自动把 tag 版本号写进 `manifest` 里。
