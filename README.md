# n8n vps hosting 总是丢 Webhook、半夜静默失败?5 个被大多数指南忽略的关键维度——RAM、CPU、网络、数据库、Uptime 实测对照，附 EvoXT 全套套餐定价表与 40% 循环折扣配置教程

如果你在搜 "n8n vps hosting"，大概率你已经踩过这类坑了：白天跑得好好的工作流，凌晨 3 点突然集体失联；Stripe 给你的 Webhook 打过来一次没人接，重试几次后直接把端点禁用；或者上个月还流畅的 PostgreSQL，这个月打开执行历史要转圈十秒。问题几乎从来不是 n8n 本身——它是一个写得很稳的 Node.js 进程——而是它赖以生存的那台 VPS 没有按"自动化大脑"的标准去选。

这篇就来认真聊聊 **n8n vps hosting** 到底要什么、大多数"最佳 VPS for n8n"榜单漏掉了什么、以及为什么一台高主频、全球 16 个机房、月付不到 $6 的 [EvoXT](https://bit.ly/EvoXt) VM，恰好踩在 n8n 的真实需求点上。文末附 EvoXT 全部 33 个套餐(3 个网络层 × 11 档规格)的完整定价表,以及一个长期可用的 40% 循环折扣码配置流程。

---

## **一、为什么 n8n vps hosting 不能套用"建站选 VPS"那一套**

市面上 90% 的"best VPS for n8n"文章,评测维度还停留在 WordPress 思路:月费、磁盘大小、首页加载速度。但 n8n 不是网站,它是一个 7×24 小时挂着的自动化大脑——监听 Webhook、按计划轮询 API、在多个步骤之间搬运数据、对接你整个工具栈。它的失败模式不是"打不开页面",而是**数据丢失、工作流半途而废、整夜没有触发**。

对 n8n 来说,真正决定成败的是这五个维度,而不是建站那套指标:

- **单核 CPU 频率**,而不是核数堆叠——n8n 的 Node.js 主进程是单线程的,Docker 镜像更新、JSON payload 解析、AI 节点的本地 embedding 计算都吃单核速度。
- **RAM 总量**,并且要为 PostgreSQL 留出独立配额——"2GB 够用"是只跑 n8n + SQLite 的开发数字,生产里 Postgres 会再吃 500MB–1GB。
- **Webhook 网络延迟**——你的 VPS 必须靠近主要集成来源(Stripe、HubSpot、GitHub),否则超时重试会让发送方直接禁用端点。
- **执行历史存储速度与增量**——NVMe SSD 的随机写速度决定 n8n 写日志会不会卡住下一步,而执行历史每个月能涨 500MB–10GB。
- **Uptime SLA 的真实档位**——99.9% 意味着每年最多 8.7 小时静默丢 Webhook,对自动化系统来说这是灾难。

EvoXT 在这几个维度上恰好都给了比较"对路"的答案:6.0 GHz 的单核主频(对比 AWS 2.4 GHz、DigitalOcean 2.2 GHz)、99.99% Uptime 保证、每周异地备份免费送、16 个全球节点让你可以把 n8n 部署在 Webhook 源头附近。这些不是营销话术,后面会用独立 benchmark 数据和官方定价页一项项对照。

> 一句话总结:n8n 不是"跑得动就行",它是"必须一直跑得动,并且能在突发负载下不卡"。选 VPS 的标准要从"网站型"切到"自动化平台型"。

---

## **二、n8n 真实资源需求:从开发到生产的分档**

n8n 官方文档写的是"2 CPU、2 GB RAM、20 GB SSD"作为最低要求。这个数字来自一个只跑 n8n + SQLite、没有队列模式、没有 Postgres 的开发场景。一旦你把它搬上生产,这个底线立刻不够用。

下面这张表是结合社区实测和多个 VPS 评测站整理出来的、按"你跑什么"对齐的配置基线,不是一刀切:

| 你的工作负载 | 推荐 RAM / vCPU | 数据库 | 队列模式 |
| --- | --- | --- | --- |
| 个人测试,几个简单工作流 | 1–2 GB / 1 vCPU | SQLite | 不需要 |
| 生产,定时 + Webhook 工作流 | 4 GB / 2 vCPU | PostgreSQL | 可选 |
| 重度并发,大 payload,AI 节点 | 8 GB / 4 vCPU | PostgreSQL | 推荐 |
| 多 worker,企业级自动化 | 16 GB / 8 vCPU | PostgreSQL + Redis | 必须 |

关键的几个"被坑经验":

**PostgreSQL 不是可选项,是生产标配。** n8n 默认带 SQLite,它是一个单文件数据库,在并发写时会上锁。两个 Webhook 同一毫秒进来,SQLite 会把写操作排队,队列一积压 n8n 就超时等锁,执行记录静默丢失——你在日志里看到 Webhook 收到了,但 UI 里就是没有执行。切到 PostgreSQL 是把 `DB_TYPE=postgresdb` 这个环境变量加上,然后给 Postgres 留 500MB–1GB 的独立 RAM,这件事大多数"2GB 够用"的文章根本没算进去。

**RAM 是首要瓶颈,不是 CPU。** 每次 Webhook 触发的工作流执行会把 payload 整个放在内存里,一个处理大 JSON 的工作流单次就能吃 150–300MB。2GB 的 VPS 上 n8n + Postgres + Docker daemon 加起来就把内存占满,Linux OOM killer 一旦出手,杀掉的通常是 Postgres——然后你的执行数据库在运行中途消失,所有进行中的工作流悄无声息失败。

**Webhook 延迟决定端点是否被禁用。** Stripe、GitHub、Slack 这类服务发 Webhook 时,如果几秒内收不到 200 响应就会重试,重试几次后直接把你的端点禁掉。你的 n8n 必须部署在靠近这些 SaaS 源头的机房。如果你的集成主要来自美国服务,选美国东海岸;主要来自欧洲,选法兰克福或伦敦。EvoXT 在美国、英国、德国、波兰、荷兰、日本东京、马来西亚、澳洲、香港、大阪都有节点,基本能覆盖大多数 SaaS 源头区域。

---

## **三、EvoXT 这个 VPS 凭什么能扛 n8n**

EvoXT 是 2020 年从马来西亚起家的厂商,定位很明确:**用预算价给到顶级单核主频**。这个定位对 n8n 这种 Node.js 单线程、吃 CPU 频率的工作负载来说几乎是为它量身定做的。

几个实打实能对得上 n8n 需求的点:

- **单核主频 6.0 GHz**,对比 AWS 2.4 GHz、Azure 2.3 GHz、DigitalOcean 2.2 GHz。n8n 主进程是单线程的,Docker 镜像更新、大 JSON 解析、AI 节点的本地 embedding 计算都吃单核。在独立 benchmark 站 VPSBenchmarks 的测试里,EvoXT 在 2025 年的"under $25"价位段拿到第二名,2022–2024 连续多年稳居多个价位段前三,一致性分数很高——说明拿到手的 VM 不是 degraded 硬件或者超卖出来的运气货。
- **99.99% Uptime 保证**,折算下来每年最多 4.4 分钟停机。这是 AWS、Google Cloud 在计算实例上承诺的同档位 SLA。EvoXT 还维护着一个公开的状态页(基于 UptimeRobot),出了事你能直接看到,不是被支持工单糊弄过去。
- **每周异地备份免费送,所有套餐都包含。** 关键词是"offsite"——备份不和你的 VM 在同一台物理机上,主机挂了备份还在。n8n 的执行历史是核心数据,有这个保底比你自己折腾 `pg_dump` 上 S3 稳得多。
- **1 Gbps 端口、企业级硬件、KVM hypervisor、Rescue Mode、Layer 3 防火墙、IPv6、私有 IP**——这些全部包含,没有"加钱才给"的隐藏项。EvoXT 的定价哲学写在官网上:"你买 $2.99 的套餐,就付 $2.99,没有带宽超额费、没有 CPU 突发费、没有 IO 突发费"。
- **16 个全球机房**,按网络质量分三档(Standard / Premium / Premium Plus),让你把 n8n 放在 Webhook 源头附近的同时,还能挑符合 GDPR 数据驻留要求的欧洲节点。
- **独立资源扩容**,不用整包升级套餐:多 1 个 vCore $3/月、多 1 GB RAM $2/月、多 1 TB 流量 $3/月(Standard 档)。n8n 这种"RAM 先涨、CPU 后涨、磁盘慢慢涨"的不均衡扩容场景,这个模块化加购模式比固定套餐省钱。

> 如果你之前在 Contabo 或某些超卖严重的低价 VPS 上跑 n8n 觉得"莫名其妙卡",换一台真正给到 6.0 GHz 单核 + KVM 隔离的 VM,你会立刻感觉到 Docker 镜像拉取、大 payload 解析这一类操作的差别。

👉 [查看 EvoXT 全部套餐和 16 个机房位置](https://bit.ly/EvoXt)

---

## **四、EvoXT 全部 33 个套餐完整定价表(Standard / Premium / Premium Plus 三档)**

下面这张表覆盖 EvoXT 官网 Pricing 页面上**所有在售套餐**,三个网络层 × 11 档规格 = 33 个套餐,一个都不漏。购买链接是已嵌入 AFF 追踪参数(`aff=1168`)的完整商品页面地址。

### **Standard Network(美国、英国、加拿大、德国、波兰、荷兰、日本东京、马来西亚、澳洲)**

| 套餐 | vCPU | RAM | 存储 | 月流量 | 备份 | 月费 | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VM-0.5 | 1 核(6.0 GHz) | 512 MB | 5 GB | 500 GB | 每周 | $2.99 | [立即部署 VM-0.5](https://console.evoxt.com/aff.php?aff=1168&pid=1) |
| VM-0.75 | 1 核(6.0 GHz) | 1 GB | 10 GB | 750 GB | 每周 | $4.99 | [立即部署 VM-0.75](https://console.evoxt.com/aff.php?aff=1168&pid=2) |
| VM-1 | 1 核(6.0 GHz) | 2 GB | 20 GB | 1,000 GB | 每周 | $5.99 | [立即部署 VM-1](https://console.evoxt.com/aff.php?aff=1168&pid=3) |
| VM-1.5 | 2 核(6.0 GHz) | 2 GB | 20 GB | 1,500 GB | 每周 | $6.95 | [立即部署 VM-1.5](https://console.evoxt.com/aff.php?aff=1168&pid=4) |
| VM-2 | 2 核(6.0 GHz) | 4 GB | 30 GB | 2,000 GB | 每周 | $11.99 | [立即部署 VM-2](https://console.evoxt.com/aff.php?aff=1168&pid=5) |
| VM-3 | 4 核(6.0 GHz) | 4 GB | 30 GB | 3,000 GB | 每周 | $14.99 | [立即部署 VM-3](https://console.evoxt.com/aff.php?aff=1168&pid=6) |
| VM-4 | 4 核(6.0 GHz) | 8 GB | 60 GB | 4,000 GB | 每周 | $23.99 | [立即部署 VM-4](https://console.evoxt.com/aff.php?aff=1168&pid=7) |
| VM-6 | 8 核(6.0 GHz) | 8 GB | 60 GB | 5,000 GB | 每周 | $29.99 | [立即部署 VM-6](https://console.evoxt.com/aff.php?aff=1168&pid=8) |
| VM-8 | 8 核(6.0 GHz) | 16 GB | 80 GB | 6,000 GB | 每周 | $47.99 | [立即部署 VM-8](https://console.evoxt.com/aff.php?aff=1168&pid=9) |
| VM-12 | 16 核(6.0 GHz) | 16 GB | 80 GB | 8,000 GB | 每周 | $60.95 | [立即部署 VM-12](https://console.evoxt.com/aff.php?aff=1168&pid=10) |
| VM-16 | 16 核(6.0 GHz) | 32 GB | 100 GB | 10 TB | 每周 | $95.99 | [立即部署 VM-16](https://console.evoxt.com/aff.php?aff=1168&pid=11) |

### **Premium Network(香港、日本大阪)**

| 套餐 | vCPU | RAM | 存储 | 月流量 | 备份 | 月费 | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VM-0.5 | 1 核(6.0 GHz) | 512 MB | 5 GB | 250 GB | 每周 | $2.99 | [立即部署 Premium VM-0.5](https://console.evoxt.com/aff.php?aff=1168&pid=1) |
| VM-0.75 | 1 核(6.0 GHz) | 1 GB | 10 GB | 250 GB | 每周 | $4.99 | [立即部署 Premium VM-0.75](https://console.evoxt.com/aff.php?aff=1168&pid=2) |
| VM-1 | 1 核(6.0 GHz) | 2 GB | 20 GB | 500 GB | 每周 | $5.99 | [立即部署 Premium VM-1](https://console.evoxt.com/aff.php?aff=1168&pid=3) |
| VM-1.5 | 2 核(6.0 GHz) | 2 GB | 20 GB | 500 GB | 每周 | $6.95 | [立即部署 Premium VM-1.5](https://console.evoxt.com/aff.php?aff=1168&pid=4) |
| VM-2 | 2 核(6.0 GHz) | 4 GB | 30 GB | 1,000 GB | 每周 | $11.99 | [立即部署 Premium VM-2](https://console.evoxt.com/aff.php?aff=1168&pid=5) |
| VM-3 | 4 核(6.0 GHz) | 4 GB | 30 GB | 1,000 GB | 每周 | $14.99 | [立即部署 Premium VM-3](https://console.evoxt.com/aff.php?aff=1168&pid=6) |
| VM-4 | 4 核(6.0 GHz) | 8 GB | 60 GB | 2,000 GB | 每周 | $23.99 | [立即部署 Premium VM-4](https://console.evoxt.com/aff.php?aff=1168&pid=7) |
| VM-6 | 8 核(6.0 GHz) | 8 GB | 60 GB | 2,000 GB | 每周 | $29.99 | [立即部署 Premium VM-6](https://console.evoxt.com/aff.php?aff=1168&pid=8) |
| VM-8 | 8 核(6.0 GHz) | 16 GB | 80 GB | 3,000 GB | 每周 | $47.99 | [立即部署 Premium VM-8](https://console.evoxt.com/aff.php?aff=1168&pid=9) |
| VM-12 | 16 核(6.0 GHz) | 16 GB | 80 GB | 3,000 GB | 每周 | $60.95 | [立即部署 Premium VM-12](https://console.evoxt.com/aff.php?aff=1168&pid=10) |
| VM-16 | 16 核(6.0 GHz) | 32 GB | 100 GB | 5,000 GB | 每周 | $95.99 | [立即部署 Premium VM-16](https://console.evoxt.com/aff.php?aff=1168&pid=11) |

### **Premium Plus Network(马来西亚 Premium)**

| 套餐 | vCPU | RAM | 存储 | 月流量 | 备份 | 月费 | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VM-0.5 | 1 核(6.0 GHz) | 512 MB | 5 GB | 150 GB | 每周 | $3.49 | [立即部署 Premium Plus VM-0.5](https://console.evoxt.com/aff.php?aff=1168&pid=1) |
| VM-0.75 | 1 核(6.0 GHz) | 1 GB | 10 GB | 250 GB | 每周 | $4.99 | [立即部署 Premium Plus VM-0.75](https://console.evoxt.com/aff.php?aff=1168&pid=2) |
| VM-1 | 1 核(6.0 GHz) | 2 GB | 20 GB | 300 GB | 每周 | $5.99 | [立即部署 Premium Plus VM-1](https://console.evoxt.com/aff.php?aff=1168&pid=3) |
| VM-1.5 | 2 核(6.0 GHz) | 2 GB | 20 GB | 300 GB | 每周 | $6.95 | [立即部署 Premium Plus VM-1.5](https://console.evoxt.com/aff.php?aff=1168&pid=4) |
| VM-2 | 2 核(6.0 GHz) | 4 GB | 30 GB | 600 GB | 每周 | $11.99 | [立即部署 Premium Plus VM-2](https://console.evoxt.com/aff.php?aff=1168&pid=5) |
| VM-3 | 4 核(6.0 GHz) | 4 GB | 30 GB | 700 GB | 每周 | $14.99 | [立即部署 Premium Plus VM-3](https://console.evoxt.com/aff.php?aff=1168&pid=6) |
| VM-4 | 4 核(6.0 GHz) | 8 GB | 60 GB | 1,000 GB | 每周 | $23.99 | [立即部署 Premium Plus VM-4](https://console.evoxt.com/aff.php?aff=1168&pid=7) |
| VM-6 | 8 核(6.0 GHz) | 8 GB | 60 GB | 1,250 GB | 每周 | $29.99 | [立即部署 Premium Plus VM-6](https://console.evoxt.com/aff.php?aff=1168&pid=8) |
| VM-8 | 8 核(6.0 GHz) | 16 GB | 80 GB | 2,000 GB | 每周 | $47.99 | [立即部署 Premium Plus VM-8](https://console.evoxt.com/aff.php?aff=1168&pid=9) |
| VM-12 | 16 核(6.0 GHz) | 16 GB | 80 GB | 2,500 GB | 每周 | $60.95 | [立即部署 Premium Plus VM-12](https://console.evoxt.com/aff.php?aff=1168&pid=10) |
| VM-16 | 16 核(6.0 GHz) | 32 GB | 100 GB | 4,000 GB | 每周 | $95.99 | [立即部署 Premium Plus VM-16](https://console.evoxt.com/aff.php?aff=1168&pid=11) |

**所有套餐通用配置**:1 Gbps 端口、KVM hypervisor、每周自动异地备份(免费)、Layer 3 防火墙、Rescue Mode、IPv6、私有 IP、EvoXT 控制面板、API 接入。

### **独立加购价(不用整包升级套餐)**

| 加购项 | 价格 |
| --- | --- |
| 额外 IP 地址 | $3 / 月 / IP(每 VM 最多 5 个) |
| 额外 vCore | $3 / 月 / 核 |
| 额外 RAM | $2 / 月 / GB |
| 额外流量(Standard) | $3 / TB |
| 额外流量(Premium) | $12 / TB |
| 额外流量(Premium Plus) | $24 / TB |
| 付费备份计划 | 按 VM 存储大小变动 |

---

## **五、按 n8n 使用场景对号入座:应该选哪个套餐**

把前面"n8n 真实资源需求"那张表,和 EvoXT 的定价对照一下,推荐档位非常清晰:

**入门测试 / 学习 n8n 用 → VM-1($5.99/月)**

2 GB RAM、20 GB NVMe、1 TB 流量、1 核 6.0 GHz。这是 n8n + SQLite 的最小可用配置,也符合官方"2 核 2GB"中 RAM 这一档的要求。用作个人学习、跑两三个简单工作流、试水 Docker 部署,完全够。配合下面的 40% 循环折扣,实付约 $3.59/月。

**生产环境,定时 + Webhook 工作流 → VM-2($11.99/月)**

2 核 + 4 GB RAM + 30 GB NVMe + 2 TB 流量。这是 n8n + PostgreSQL 的真正起点:Postgres 拿走 500MB–1GB,n8n 主进程 500MB,Docker daemon 200MB,还剩 2GB+ 给并发执行留余量。折扣后约 $7.19/月,对比 n8n Cloud 的 Starter 套餐 €24/月(只给 2,500 次执行 + 5 个活跃工作流),自托管的成本优势在这里就开始显现。

**重度并发 / AI 节点 / 大 payload → VM-4($23.99/月)**

4 核 + 8 GB RAM + 60 GB NVMe + 4 TB 流量。如果你用 n8n 的 LangChain 节点、AI agent、处理大 JSON 转换,或者已经跑 20+ 工作流并准备上队列模式,这个档位是甜点。8GB RAM 足够同时容纳 n8n 主进程 + Postgres + Redis + 2 个 worker。折扣后约 $14.39/月。

**企业级,多 worker 队列模式 → VM-8($47.99/月)**

8 核 + 16 GB RAM + 80 GB NVMe + 6 TB 流量。队列模式下每个 worker 是独立 Node.js 进程,各占 200–500MB;8 核能撑 4 个 worker 不互相抢 CPU;16GB RAM 让 Postgres、Redis、n8n 主进程、4 个 worker 全部能舒服运行。折扣后约 $28.79/月——这比 n8n Cloud Pro(€60/月,1 万次执行)便宜得多,执行次数还不限量。

> 实操建议:不要一上来就买大套餐。先 VM-1 或 VM-2 起步,跑两周真实工作流,在 SSH 里 `htop` + `docker stats` 看哪个资源先触顶——通常是 RAM 先满。然后用 EvoXT 的独立加购功能,只加 RAM 不动其他,这样比整包升级套餐省。

👉 [从 VM-2 起步部署生产 n8n](https://console.evoxt.com/aff.php?aff=1168&pid=5)

---

## **六、在 EvoXT 上把 n8n 跑起来的完整流程**

EvoXT 的部署速度官方说 2.5 分钟内可用,实测从付款到拿到 SSH 也确实在这个量级。整个流程大致是:

1. **选套餐和机房**:登录 [EvoXT 控制台](https://bit.ly/EvoXt),按上面的对照表选 VM-2 或更高,选一个离你主要 Webhook 源头最近的机房(美国 SaaS 为主就选美国节点,欧洲为主选德国/波兰/荷兰)。
2. **选操作系统**:推荐 Ubuntu 22.04 或 24.04 LTS,n8n 社区文档对 Ubuntu 的支持材料最多。
3. **拿到 IP 和 root 密码**:部署完成后控制面板会直接显示。
4. **SSH 进服务器,装 Docker**:
   bash
   curl -fsSL https://get.docker.com | sh
   sudo usermod -aG docker $USER
   
5. **创建 n8n + PostgreSQL 的 docker-compose.yml**:这是生产配置,带数据库和持久化:
   yaml
   version: "3.8"
   services:
     postgres:
       image: postgres:16
       environment:
         POSTGRES_USER: n8n
         POSTGRES_PASSWORD: change_me
         POSTGRES_DB: n8n
       volumes:
         - pg_data:/var/lib/postgresql/data
       restart: unless-stopped

     n8n:
       image: docker.n8n.io/n8nio/n8n
       environment:
         DB_TYPE: postgresdb
         DB_POSTGRESDB_HOST: postgres
         DB_POSTGRESDB_USER: n8n
         DB_POSTGRESDB_PASSWORD: change_me
         DB_POSTGRESDB_DATABASE: n8n
         N8N_HOST: n8n.yourdomain.com
         WEBHOOK_URL: https://n8n.yourdomain.com/
         N8N_ENCRYPTION_KEY: random_long_string
       ports:
         - "5678:5678"
       volumes:
         - n8n_data:/home/node/.n8n
       depends_on:
         - postgres
       restart: unless-stopped

   volumes:
     pg_data:
     n8n_data:
   
6. **启动**:`docker compose up -d`,然后访问 `http://你的EvoXT_IP:5678` 完成 n8n 初始化。
7. **配反向代理 + HTTPS**:用 Caddy 或 Nginx 把 5678 端口转到 443,签 Let's Encrypt 证书。这是让 Webhook URL 真正能被外部服务正常调用的关键一步——n8n 内部跑 5678,但对外必须用 443,否则 Stripe、GitHub 这类服务会因为端口非标准而拒绝。
8. **设防火墙**:在 EvoXT 控制面板的 Layer 3 防火墙里只开放 22(SSH)、80/443(HTTP/HTTPS)、5678(调试用,生产可以关掉)。

整个过程,如果你照着官方 Docker 文档和上面的 compose 文件走,30 分钟内能跑通生产配置。

---

## **七、安全、扩容、Webhook 不丢的几个关键设置**

部署完只是第一步,n8n vps hosting 真正的功夫在运维细节上。这几个是常被忽略但直接决定稳定性的设置:

**1. `WEBHOOK_URL` 必须设成你的公网域名,不是 localhost。**

如果不设,Webhook URL 会默认生成 `http://localhost:5678/webhook/xxx`,外部服务调用时直接超时。这个环境变量必须是你反向代理后对外暴露的完整 HTTPS 地址。这是 n8n 社区里出现频率最高的问题之一。

**2. `N8N_ENCRYPTION_KEY` 必须手动设,且备份好。**

n8n 用这个 key 加密存在数据库里的所有 API 凭证。如果不设,n8n 会自动生成一个——但如果你重建容器或迁移服务器时没带上这个 key,所有 credential 都会变成无法解密的垃圾。EvoXT 的每周异地备份会保护你的数据库,但你得自己把这个 key 单独记下来,放在密码管理器里。

**3. 切到 PostgreSQL 后,定期清理执行历史。**

n8n 把每次执行都存数据库,几个月下来一个活跃实例能涨 1GB 以上。PostgreSQL 查执行历史会变慢。可以在 n8n 的 Settings → Execution Data 里设自动清理策略(比如保留 14 天),或者用 `pg_dump` 定期备份后用 `VACUUM FULL` 压缩。

**4. 上量之后开队列模式。**

工作流超过 20 个、或者有 AI 节点吃 CPU 的时候,单进程的 n8n 主进程会成瓶颈。队列模式是用 Redis 做 broker,主进程只接 Webhook,worker 进程池负责执行。VM-4 及以上的套餐都够你跑 2 个 worker。配置上就是把 `EXECUTIONS_MODE` 改成 `queue`,再加一个 Redis 容器和 `n8n-worker` 服务。

**5. 监控 RAM,别让 OOM killer 杀到 Postgres。**

在 EvoXT 控制面板的 Monitoring 里你能看到 VM 的实时资源占用。也可以 SSH 进去用 `htop` 和 `docker stats` 看。如果 RAM 长期接近上限,先用独立加购加 2GB RAM($4/月),不要等到 OOM 把 Postgres 杀掉才反应过来。

---

## **八、40% 循环折扣码:从 $5.99 降到 $3.59 的配置流程**

EvoXT 有一个长期可用的循环折扣(不是首月特价),折扣力度 40%,适用于 VM-1 及以上套餐,每月续费都生效。多个第三方优惠码聚合站(hostingcouponspot、vectortemplates、proxycoupons)都验证过同一个级别的折扣。

**应用流程**:

1. 从 [AFF 链接](https://bit.ly/EvoXt)进入 EvoXT 控制台并登录。
2. 选套餐、选机房、选操作系统,进入结账页。
3. 在 "Promotional Code" 字段填入优惠码(目前多个第三方验证可用的是 `EVOXT595`,也有 `AFF1129-hostspot`、`BHW595` 等同效码)。
4. 点 "Apply",订单总额会立即按 60% 计费(即 40% off)。
5. 完成支付,折扣每月自动续。

**折扣后实际月费对照**(VM-1 及以上):

| 套餐 | 原价 | 40% off 后 |
| --- | --- | --- |
| VM-1 | $5.99 | ~$3.59 |
| VM-1.5 | $6.95 | ~$4.17 |
| VM-2 | $11.99 | ~$7.19 |
| VM-3 | $14.99 | ~$8.99 |
| VM-4 | $23.99 | ~$14.39 |
| VM-6 | $29.99 | ~$17.99 |
| VM-8 | $47.99 | ~$28.79 |
| VM-12 | $60.95 | ~$36.57 |
| VM-16 | $95.99 | ~$57.59 |

也就是说,跑生产级 n8n(PostgreSQL + 2 核 + 4GB RAM)的 VM-2,折扣后月付约 $7.19。对比 n8n Cloud Starter 的 €24/月(只给 2,500 次执行 + 5 个工作流),自托管在执行量和工作流数量上都是**无限**——成本却只有不到三分之一。

> 优惠码有时效性,以下单时 EvoXT 系统实际接受为准。如果某个码失效了,在结账页换另一个同档码重试即可。

👉 [立即应用 40% 循环折扣部署 EvoXT VM](https://bit.ly/EvoXt)

---

## **九、自托管 n8n vs n8n Cloud vs Zapier:成本对照**

把"为什么选 EvoXT 跑 n8n"这件事放到更大的成本视角下看,会更清楚。

| 方案 | 月费 | 执行次数上限 | 活跃工作流上限 | 数据控制 |
| --- | --- | --- | --- | --- |
| n8n Cloud Starter | €24 (~$26) | 2,500 | 5 | 数据存 n8n 服务器 |
| n8n Cloud Pro | €60 (~$65) | 10,000 | 50 | 数据存 n8n 服务器 |
| Zapier Starter | $19.99 | 750 tasks | 3 Zaps | 数据过 Zapier |
| Zapier Professional | $49 | 2,000 tasks | 30 Zaps | 数据过 Zapier |
| **EvoXT VM-2 自托管(折扣后)** | **~$7.19** | **无限** | **无限** | **数据在你自己 VM** |
| **EvoXT VM-4 自托管(折扣后)** | **~$14.39** | **无限** | **无限** | **数据在你自己 VM** |
| **EvoXT VM-8 自托管(折扣后)** | **~$28.79** | **无限** | **无限** | **数据在你自己 VM** |

一个中等活跃的 n8n 实例,30 个工作流 + 定时 + Webhook,每个月轻松跑 5,000–15,000 次执行。在 n8n Cloud 上要 Pro 套餐(€60),在 Zapier 上要 Professional 起步($49,2,000 task)。同样这个负载,EvoXT VM-2 折扣后 $7.19 就能搞定,而且执行和工作流都不限量——**一年能省 $400–$600**。

唯一的真实代价是:你需要会用 Docker、会 SSH、会做基本 Linux 运维(每月大概 30 分钟更新镜像、做备份)。如果你或团队里有人能搞定这些,自托管在成本和数据控制权上的优势是压倒性的。

---

## **十、关于 EvoXT 跑 n8n 你可能还想问的几个问题**

**Q1:EvoXT 的 1 核 6.0 GHz 比 DigitalOcean 1 核 2.2 GHz 真的快那么多吗?对 n8n 有实际意义吗?**

在单线程任务上,主频差距会直接反映在执行时间上。n8n 主进程是 Node.js 单线程,Docker 镜像更新(每次拉新版本时会跑 30–90 秒 100% 单核占用)、大 JSON payload 解析、AI 节点的本地 embedding 计算都吃单核速度。在 VPSBenchmarks 的独立测试里,EvoXT 的单核分数在同价位段排名靠前,这个差距不是营销话术。

**Q2:EvoXT 支持哪些支付方式?可以用加密货币吗?**

支持信用卡、借记卡、PayPal、Bitcoin、USDt(Tron 网络)。账单周期可选月付到 3 年预付,还可以预先充值到 EvoXT 账户余额,系统会自动从余额扣后续账单。对隐私敏感的用户,Bitcoin 支付是友好选项。

**Q3:每周异地备份够吗?生产环境要不要再做额外备份?**

每周备份是保底,适合大多数中小规模 n8n 实例。如果你的工作流跑得很重、执行历史很重要,建议再额外加一个每日 `pg_dump` 上传到外部存储(S3、Backblaze B2 等)。EvoXT 也提供付费备份计划,按 VM 存储大小定价,可以选更高频率。

**Q4:支持退款吗?试一下不合适怎么办?**

EvoXT 提供 14 天退款保证。建议先 VM-1 起步跑两周,如果性能不满足,退款或升级到更高套餐都方便。注意:GFW 相关的 IP 封锁问题不在退款范围(如果你买亚洲节点 IP 被中国防火墙封了),建议中国大陆用户优先选美国或欧洲节点。

**Q5:能在同一台 EvoXT VM 上同时跑 n8n 和其他服务吗?**

技术上可以,但不推荐把生产 n8n 跟其他高负载服务放同一台——n8n 是 7×24 监听 Webhook 的自动化大脑,任何资源争抢都可能造成 Webhook 超时。更好的做法是用 EvoXT 的低档套餐(VL-0.75 或 VM-1)跑辅助服务,主 VM 专门留给 n8n。私有 IP 之间通信不消耗公网流量,适合多 VM 协同。

**Q6:队列模式(worker + Redis)在 EvoXT 上怎么部署?**

VM-4 及以上配置都够。在前面那个 docker-compose.yml 基础上加一个 Redis 服务,把 n8n 主进程的 `EXECUTIONS_MODE` 设为 `queue`,再加一个 `n8n-worker` 服务副本数设为 2–4。Redis 占 256MB 左右,每个 worker 占 200–500MB,VM-4 的 8GB RAM 完全够用。

---

## **结语:n8n vps hosting 选对的标志,是它消失在你的注意力里**

跑得好的 n8n vps hosting 有一个反直觉的特征:**你会忘了它的存在**。工作流准时触发,Webhook 永远有人接,执行历史几个月下来查询还是秒开,凌晨 3 点没有任何告警弹出来。这种"无感"才是生产级 n8n 的目标状态,而不是"看起来很快"。

EvoXT 在这套标准下是一个很合理的选项:6.0 GHz 单核主频对上 n8n 的 Node.js 单线程天性;99.99% Uptime 给 Webhook 一个不会经常失联的端点;每周异地备份给执行历史一个保底;16 个全球机房让你把 n8n 放在 Webhook 源头附近;33 个套餐从 $2.99 到 $95.99 逐档可升,加上 40% 循环折扣,生产配置月付不到 $8。

如果你已经厌倦了 n8n Cloud 的执行次数限制,或者受够了某台超卖 VPS 半夜 OOM 把 Postgres 杀掉,从 [VM-2 起步](https://console.evoxt.com/aff.php?aff=1168&pid=5)、装上 Docker、跑两周真实工作流,该不该升级、升到哪一档,数据会自己告诉你答案。

👉 [从 EvoXT VM-2 开始部署生产 n8n(40% 循环折扣后约 $7.19/月)](https://console.evoxt.com/aff.php?aff=1168&pid=5)

👉 [查看 EvoXT 全部 33 个套餐和 16 个机房位置](https://bit.ly/EvoXt)
