# papercut-to-animation · 剪纸动画创作平台

把一张张剪纸拍下来，抠掉背景，交给一个会自己「活起来」的 3D 蝴蝶生态 —— 学生上传的素材与教师选定的音乐在同一个 Three.js 场景里合成一段带分镜的动画。

这是 ArtClassroom 平台上的一个**作品化形态**：相比同源的 [ArtClassroom](https://github.com/leoxool/ArtClassroom)，这里更聚焦于「拍摄 → 抠像 → 3D 演出」这条创作链路，并把整套系统做成了可容器化部署的完整形态。

## 项目简介

一件剪纸作品要变成动画，需要同时解决三件事：

**画面** —— 学生的剪纸拍摄后进入 `removeBackground`，按容差与背景色抠像，保留纸片轮廓与原始颜色。

**表演** —— `MVDirector` 是这个作品的导演。它读取分镜表 `screenplay.js` 与演员时间轴 `timeline_actors.js`，按当前时间求值，切换镜头、跟踪主角、插值运镜，并推动粉彩背景色板轮转。场景里的蝴蝶不是动画资源，而是一个可被导演随时改写状态的「生态」——教师在 App 内重置时，会清空整个蝴蝶生态。

**声音** —— `love.mp3` 作为配乐，与镜头调度一起构成最终演出。

教师端提供实时预览与学生作品管理，学生端完成素材采集与提交，整套链路通过 WebSocket 与 Node.js 服务端打通。

## 核心功能

### 创作链路

| 阶段 | 实现 |
|---|---|
| 拍摄 | 摄像头采集学生作品素材 |
| 抠像 | `removeBackground`（容差 + 背景色 + `advanced` 算法） |
| 标准化 | `getSquareCanvas512` 生成统一方形画布 |
| 演出 | `MVDirector` 按分镜与时间轴调度镜头 |
| 生态 | 场景内蝴蝶群，支持主角覆盖与整体重置 |
| 配乐 | `love.mp3` 同步播放 |

### 实时协同

- 4 位数字教室码接入（`ClassroomContext`）
- WebSocket 维护在线学生与素材提交队列
- `Teacher/LivePreview` 实时预览、`Teacher/StudentWorksViewer` 作品浏览

### 三端工作台

| 端 | 组件 |
|---|---|
| 教师 | `Teacher/TeacherDashboard`、`LivePreview`、`StudentWorksViewer` |
| 管理员 | `Admin/AdminDashboard` |
| 通用 | `ProjectManager`、`CreateProjectDialog`、`ChaosGallery`、`UserLoginDialog`、`UserSettingsDialog` |

## 技术栈

| 领域 | 选型 |
|---|---|
| 前端框架 | React 19 + Vite |
| 3D 渲染 | Three.js 0.182 + 自定义 GLSL 着色器 |
| 实时通信 | WebSocket |
| 服务端 | Node.js + Express（API + WebSocket，`server/`） |
| 部署 | Docker Compose + Nginx 反向代理 |
| 样式 | Tailwind CSS |

## 快速开始

### 本地开发

```bash
npm install
npm run dev          # http://localhost:5173
npm run dev:lan      # 局域网访问，供学生设备接入
npm run build
npm run lint
```

服务端依赖需单独安装：

```bash
cd server && npm install
```

### 容器化部署

仓库提供完整的生产部署蓝图：

```bash
docker compose -f docker-compose.artclassroom.yml up -d
```

Nginx 将前端、API 与 WebSocket 收敛到同一入口：

| 路径 | 转发目标 | 说明 |
|---|---|---|
| `/` | 前端容器 `:80` | SPA 静态资源，未命中回退 `index.html` |
| `/api` | `localhost:3002` | API 服务，含 WebSocket 升级头透传 |
| `/ws` | `localhost:8080` | WebSocket 实时通道 |

关键配置文件：

| 文件 | 作用 |
|---|---|
| `docker-compose.artclassroom.yml` | 三服务编排（前端 / API / Supabase 网络） |
| `Dockerfile.frontend` | 前端镜像构建 |
| `server/Dockerfile` | 服务端镜像构建 |
| `nginx.conf` | 反向代理与 WebSocket 升级配置 |

## 目录结构

```
src/
├── components/
│   ├── Admin/                # 管理员端
│   ├── Teacher/              # 教师端
│   ├── ChaosGallery.jsx
│   ├── ProjectManager.jsx
│   ├── CreateProjectDialog.jsx
│   ├── LoadingScreen.jsx
│   └── UserLoginDialog.jsx / UserSettingsDialog.jsx
├── contexts/                 # Classroom / Project / User
├── data/                     # screenplay.js、timeline_actors.js、love.mp3
├── logic/
│   └── MVDirector.js         # 镜头导演与蝴蝶生态调度
└── utils/
    ├── imageProcessing.js    # getSquareCanvas512、removeBackground
    └── constants.js

server/                       # API + WebSocket + 数据访问层
public/assets/stage.glb       # 3D 舞台模型
```

## 相关文档

- [MERGE_TO_MAIN_REPORT.md](./MERGE_TO_MAIN_REPORT.md) —— 分支合并记录，可参考本形态的演进脉络

## 许可

MIT License，见 [LICENSE](./LICENSE)。

> **部署提示**：`docker-compose.artclassroom.yml` 中的数据库地址与密钥为示例值，正式部署前请务必替换为自有配置，并通过环境变量注入而非写入文件。

本项目为教学实验作品，剪纸素材版权归各自创作者所有。
