# StarKids · 小朋友奖励乐园

每天睡前把绘本放回书架，攒够五次，周末就由孩子选一部全家一起看的电影。

StarKids 用两个独立账号记录这份约定。家长在管理端定任务、设分值、审核兑换；孩子在自己的页面提交任务，看还差多少分，决定攒着换奖励，还是先去看看自己的宠物。数据可以放在家里的电脑或 NAS 上。

[第一次使用](#family) · [本地试用](#local) · [Docker 部署](#docker) · [备份](#backup) · [开发参考](#dev)

[![Next.js](https://img.shields.io/badge/Next.js-15.4-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-blue?logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Prisma](https://img.shields.io/badge/Prisma-7.8-2D3748?logo=prisma)](https://www.prisma.io/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4.2-38B2AC?logo=tailwind-css)](https://tailwindcss.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker)](https://www.docker.com/)

<a id="family"></a>

## 第一次使用：一起定一条规则

服务启动后，先从登录页点「没有账号？去注册」。**注册账号和加入家庭是两步**，第二个账号不用重新建一个家庭。

1. **家长建家庭。** 用邮箱和密码注册并登录，创建家庭。让孩子用另一个账号登录，输入邀请码加入同一个家庭。也可以从家长端添加小朋友。
2. **先设一个够得着的奖励。** 比如「周末选电影」需要 10 分。把谁来兑现、什么时候兑现提前说好。
3. **再建一项日常任务。** 例如「睡前把绘本放回书架」，每次 2 分，分配给孩子。第一次建议用手动审核，方便双方熟悉流程。
4. **换到孩子的账号试一次。** 提交完成后，家长审核通过，再一起看积分记录。攒够 10 分后，孩子在商城申请兑换，家长处理申请。

上面的分值是示例，不是系统默认值。想让孩子做满五次刚好兑换，先检查积分倍率、每日上限和重置周期。

| 家里想解决的问题 | 可以怎么设置 |
| --- | --- |
| 每天收玩具和周末大扫除，频率不一样 | 分别设为日常任务和一次性任务，按成员分配；熟悉的任务可以开启自动审批。 |
| 两个孩子都想兑换同一件奖品 | 在商城设置库存、每人限购或兑换冷却时间。 |
| 想知道上周的积分花在哪了 | 先查积分收支记录，再到家长端看成员统计、任务分类和趋势。 |
| 想给孩子留点惊喜 | 设置隐藏成就，或者和孩子一起看宠物成长、喂食和换装。 |

<a id="local"></a>

## 本地试用：SQLite

准备 Node.js 22.12+ 和 npm 10+。只在电脑上试用，不需要另装 PostgreSQL。

```bash
git clone https://github.com/Panda-995/StarKids.git
cd StarKids
npm install
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

把最后一条命令的输出填到项目根目录的 `.env`，不要把密钥提交到仓库。

```dotenv
AUTH_SECRET=换成刚才生成的随机字符串
AUTH_URL=http://localhost:3000
NEXT_PUBLIC_APP_URL=http://localhost:3000
DATABASE_URL=file:./dev.db
```

```bash
npm run db:generate
npm run db:push
npm run dev
```

打开 [http://localhost:3000](http://localhost:3000)。本地 [Prisma 配置](prisma.config.ts) 指向 `file:./dev.db`，应用读取 [数据库连接配置](src/lib/db.ts)。两处应指向同一份数据库。只想试用自己的家庭账号时，跳过示例数据导入即可。

<a id="docker"></a>

## NAS 部署：Docker Compose + PostgreSQL

仓库的 [docker-compose.yml](docker-compose.yml) 直接拉取 `ghcr.io/panda-995/starkids` 和 PostgreSQL 17 镜像，不会在本地构建应用。可以单独下载这份配置放到新目录，也可以用上面克隆的仓库。若已启动本地开发服务，请先停掉它，避免占用 3000 端口。

### 1. 配置访问地址

在 Compose 文件同级准备 `.env`。下例假设 NAS 地址是 `192.168.1.20`，请换成家里实际使用的地址。用手机登录时，`localhost` 指的是手机，不是 NAS。

```dotenv
AUTH_SECRET=替换为独立生成的随机长密钥
AUTH_URL=http://192.168.1.20:3000
NEXT_PUBLIC_APP_URL=http://192.168.1.20:3000
IMAGE_TAG=latest
```

也可以用 `openssl rand -hex 32` 生成密钥。使用反向代理时，两个地址都填最终访问的 HTTPS 地址。注意，镜像构建时可能已把 `NEXT_PUBLIC_*` 写入前端，修改运行时变量不一定能改变已打包的链接。

### 2. 首次启动前，修改数据库配置

原配置把数据库端口映射到宿主机，并在两个地方使用同一个示例密码。仅供 StarKids 使用时，建议在首次初始化前调整：

- 删除 **db 服务**下的 `ports:` 及其下一行 `- "5432:5432"`。保留 **app 服务**的端口映射。容器之间仍通过 `db:5432` 通信。
- 将 `db` 中的 `POSTGRES_PASSWORD` 和 `app` 中 `DATABASE_URL` 的密码部分改成同一个新密码。可以另生成一串随机十六进制字符，避免连接串中的特殊字符需要转义。不要复用 `AUTH_SECRET`。
- 如果已有数据库，修改 Compose 环境变量不会自动修改库内密码。先备份，不要删除数据卷重新初始化。

### 3. 启动并确认服务

```bash
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=80 app db
```

数据库健康检查通过后，应用的[启动脚本](docker-entrypoint.sh)会尝试执行 `prisma migrate deploy`。确认应用正常启动，再用浏览器打开前面填写的地址。若容器反复重启，先查看日志中的数据库连接和迁移错误；本地开发的 SQLite 初始化命令不能替代 PostgreSQL 迁移。

> **从源码构建时注意**：[Dockerfile](Dockerfile#L22-L30) 先把 Prisma 配置切到 PostgreSQL，生成客户端后又执行 `COPY . .`。当前 [.dockerignore](.dockerignore) 未排除本地 SQLite 的 schema 和配置文件，这一步会将它们复制回来。正式使用前，先用独立的空测试库验证迁移、注册和创建家庭，再重启容器确认数据仍在。预构建镜像请按实际版本验证。

<a id="backup"></a>

## 备份与更新

- **本地试用**：停掉开发服务，备份实际使用的 SQLite 数据库文件。
- **Docker**：家庭数据保存在 PostgreSQL 的 `pgdata` 卷。下例在 Bash 中执行，沿用仓库默认的数据库名和用户名。请把导出文件再复制到另一台设备，并在独立测试库验证可恢复性。

```bash
docker compose exec -T db pg_dump -U starkids -d starkids -Fc > "starkids-$(date +%Y%m%d-%H%M%S).dump"
```

确认备份后，用 `docker compose pull` 和 `docker compose up -d` 更新。日常停服用 `docker compose stop`，不要加删除卷的选项。SQLite 试用数据不会随 Docker 启动自动转入 PostgreSQL。

<a id="dev"></a>

## 开发参考

- [数据库模型](prisma/schema.prisma)：家庭成员、任务提交、积分流水、奖励兑换、宠物和成就。
- [认证](src/auth.ts) 与 [家庭操作](src/lib/actions/family.ts)：账号登录、创建家庭、加入家庭与添加成员。
- [npm 脚本](package.json)：`npm run db:studio` 浏览本地数据，`npm run db:seed` 写入示例数据，仅建议在空的测试库使用。
- [镜像构建](Dockerfile) 与 [Compose](docker-compose.yml)：如需邮件服务，在 Compose 中配置 `EMAIL_SERVER_HOST`、`EMAIL_SERVER_PORT`、`EMAIL_SERVER_USER`、`EMAIL_SERVER_PASSWORD` 和 `EMAIL_FROM`。

<details>
<summary>接口速查</summary>

注册和添加小朋友的接口读取表单数据。其余接口的参数、登录态与权限校验请以 [路由实现](src/app/api) 为准。

### 认证 / Authentication

| 方法 Method | 路径 Path | 说明 Description |
|------------|----------|------------------|
| `POST` | `/api/register` | 用户注册 / User registration |
| `POST` | `/api/auth/*` | NextAuth 认证 / NextAuth authentication |

### 管理端 / Admin

| 方法 Method | 路径 Path | 说明 Description |
|------------|----------|------------------|
| `GET` | `/api/admin/analytics` | 获取分析数据 / Get analytics |
| `GET` | `/api/admin/achievements` | 获取成就列表 / Get achievements |
| `GET` | `/api/admin/outfits` | 获取装扮列表 / Get outfits |
| `GET` | `/api/tasks` | 获取任务列表 / Get tasks |
| `POST` | `/api/tasks` | 创建任务 / Create task |
| `POST` | `/api/tasks/[taskId]/assign` | 分配任务 / Assign task |
| `GET` | `/api/shop` | 获取商城数据 / Get shop data |
| `GET` | `/api/points/config` | 获取积分配置 / Get points config |
| `POST` | `/api/points/config` | 更新积分配置 / Update points config |
| `GET` | `/api/family/members` | 获取家庭成员 / Get family members |
| `POST` | `/api/family/add-kid` | 添加小朋友 / Add kid |
| `GET` | `/api/notifications` | 获取通知 / Get notifications |

### 儿童端 / Kids

| 方法 Method | 路径 Path | 说明 Description |
|------------|----------|------------------|
| `GET` | `/api/kids/me` | 获取个人信息 / Get my info |
| `GET` | `/api/kids/tasks` | 获取我的任务 / Get my tasks |
| `GET` | `/api/kids/shop` | 获取积分商城 / Get shop |
| `GET` | `/api/kids/pet` | 获取我的宠物 / Get my pet |
| `GET` | `/api/kids/achievements` | 获取我的成就 / Get my achievements |

</details>

## 许可证

[GNU Affero General Public License v3.0](LICENSE) · [Panda-995 / StarKids](https://github.com/Panda-995/StarKids)

---

## Support | 支持

如果这个项目对你有帮助，欢迎赞赏支持！

<p align="center">
  <img src=".github/赞赏码.png" width="200" alt="赞赏码">
  <br>
  <sub>赞赏码</sub>
</p>
