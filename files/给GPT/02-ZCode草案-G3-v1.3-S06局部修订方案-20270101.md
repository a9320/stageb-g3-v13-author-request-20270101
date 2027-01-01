# G3 v1.3 · S06 局部修订方案（草案 · 待 GPT 复核 / 用户确认）· 2027-01-01

> 依据：**GPT建议127**（S06 阻塞裁定：接受 attempts 1–3；方向 A = v1.3 S06 局部修订；保留 run `g3-r3-20270101` 与 S00–S05 严格条件；现场保全）。
> 性质：**修订方案草案（仅文档，不构成执行授权）**；v1.2 FINAL（112,582 B `a7afa91f…79d4dc`）保持冻结只读，不改一字。
> run-id：`g3-r3-20270101`；EV：`ic27-tmp/g3-r3-20270101/`。

## 一、修订范围（只改 S06 时限 + 必要版本化脚本；其余全部不变）

| 项 | v1.2 FINAL | v1.3 草案 | 说明 |
|---|---|---|---|
| S06 OS RuntimeMaxSec | 900 s | **3600 s** | §3.6 表 + §7.2 表 |
| S06 构建命令 timeout（g3_build 内） | `timeout 840s` | **`timeout 3540s`** | OS−timeout = 60 s 余量，与 v1.2 一致 |
| S06 scope 内命令 | `bash "$EV/scripts/g3_build.sh"` | **`bash "$EV/scripts/g3_build_v13.sh"`**（新文件名，新 SHA） | 原 `g3_build.sh` 保持不动、SHA 不变 |
| 驱动（S06 用） | `g3_driver.py` | **`g3_driver_v13.py`**（新文件名，新 SHA）：仅 STEPS["06"] 换新脚本，其余逐字相同 | 原 `g3_driver.py` 不动 |
| S06 前置核验 | 无独立脚本 | **`g3_s06_precheck_v13.sh`**（新文件名，新 SHA） | 6 项前置核验（见 §三） |
| 其余 S00–S05、S07–S13、allowlist、隔离、监督、证据结构 | — | **全部不变**（逐字） | 原 S00–S05 证据只读保留 |

**不动清单**：v1.2 FINAL 文本 / S00 的 script-hashes / `g3_build.sh`、`g3_driver.py` 等原 25 个脚本 / BUILD allowlist（8 主机）/ 隔离脚本与规则 / watchdog·S1·S2（含 S1 判定标准）/ 预算监控 / 代理 v1.1.3 / S00–S05 证据 / attempts 1–3 失败记录 / `00-precheck/{gate0-env-normalize,proxy-v11}` / `08-budget`。

## 二、时限修订论证（GPT127 要求：结合剩余下载量、实测速率、监督停止余量）

**实测数据（v1.2 Gate B，已归档）**：

| 项 | 值 | 来源 |
|---|---|---|
| 链路速率（本 run S01 github） | 9.8–12.4 kB/s | `01-network/allowlist-git/proxy.log`（412,594 B/41.0 s；698,936 B/55.0 s） |
| 链路速率（Gate A V1） | 9.3 kB/s | 2,513,550 B / 271.4 s |
| 链路速率（本次测速） | 12.4 kB/s | cdn main APKINDEX 371,776/539,224 B in 30.0 s |
| attempt2 | 840 s 到 rc=124；apk 3/16；收到 4,148,126 B（4.9 kB/s） | `03-image/build-attempt2/build.log` |
| attempt3 | 840 s 到 rc=124；apk 5/16（到 `python3 3.14.11-r0`）；收到 10,918,576 B（13.0 kB/s） | `03-image/build-attempt3/build.log` |
| 已观测上限 | 840 s × 13.0 kB/s ≈ **10.9 MB**（此时 apk 仅 5/16） | attempt3 |
| 剩余下载（估算） | apk 剩 11 包（含 pycache 等）+ `pip install --upgrade pip` + `pip install Flask colorama`；总构建下载粗估 **~20–30 MB** | attempt3 位置 + Dockerfile.effective #6/#7/#8 |

**修订候选**：`OS RuntimeMaxSec 900 → 3600 s`；`timeout 840 → 3540 s`。
- 3540 s × 13.0 kB/s ≈ **46 MB** 上限（attempt3 实际下载量 10.9 MB 的 ~4.2 倍；粗估总量 20–30 MB 的 ~1.5–2.3 倍余量）。
- 监督停止余量：OS − timeout = 60 s（与 v1.2 的 900−840 相同）；WD 按 §3.2(3) 真单调时钟公式计算（OS=3600）；S1/S2/watchdog 脚本与参数不变；预算监控须连续覆盖该窗口（pid 23164 持续运行；keepalive `sleep` 需在重试前保持/续挂——sleep 474 始于 15:03:38，若重试在其到期（19:03:38）前开始且步骤 ≤ 60 min 内完成即够；v1.3 授权后执行前将复核 keepalive 剩余并记录）。
- 若 GPT 认为 3600/3540 仍不足或过大，按其裁定值调整（本方案先列候选）。

## 三、S06 前置核验（新脚本 `g3_s06_precheck_v13.sh`，S06 scope 内首段执行；只读）

按 GPT127「新增 S06 前置核验：预算监控 PID 23164 身份和新鲜度、Docker Engine 状态、代理身份和监听、隔离状态、buildx 状态、daemon 资源状态」：

1. **预算监控**：`08-budget/budget_state.json` 内容 pid==23164、`proc_start_utc_filetime`==134432544319860552、`ts` 新鲜（mtime/ts ≤ 10 s）、status OK；Windows 侧身份（vm 外）由编排层另行核对并记录。
2. **Docker Engine**：`systemctl is-active docker.service docker.socket containerd.service` = active×3；`docker version` / `docker info`（ServerVersion 29.10.2 / Arch / Cgroup）。
3. **代理身份和监听**：pid 1442 存活（cmdline = `/root/g3/g3_allowlist_proxy.py --port 18080 --allow <ALLOW_BUILD 8 主机> --log …/allowlist-build/proxy.log`；starttime=24127）；`ss -lntp` 127.0.0.1:18080 属 pid 1442；proxy.log 首行 `allow` = 8 主机（含 cdn.alpinelinux.org）、`idle_timeout`=600.0。
4. **隔离状态**：§2.2 ① 六项（rule 100 `fwmark 0x1`→table 100；main 无默认路由；table 100 default via 172.18.16.1；IPv6 仅 link-local；rp_filter all=0 / eth0=0）。
5. **buildx 状态**：`docker buildx version` v0.39.1；`docker buildx inspect`（driver docker / Status running / BuildKit v0.35.2 / network host）；`/etc/docker/daemon.json` 不存在。
6. **daemon 资源状态**：`docker ps -a` 空；`docker images -a --digests --no-trunc` 仅基线 1 个（`python <none>` digest `7daf79…` 84.1MB）；`docker network ls` 3 基线；`docker volume ls` 空；`docker system df -v` build cache 20.78 MB。
输出：`03-image/build-v13-precheck/precheck-v13.txt`（+ `MANIFEST`）；任一不符 → `BLOCKED_ENV` 停（不继续构建）。

## 四、S1 `OP_ZOMBIE_DETECTED` 调查（保留判定；只读）

- **保留**：`g1e_s1.py` 不改、判定标准不改、不关 S1；若 v1.3 S06 再触发 → 照旧写 `block-s1.status`、停步、记录（不绕过）。
- **已掌握事实（attempt1）**：barrier 释放后 op 执行 `g3_build.sh`：先 `g3_compose_effective.py`（15:07:41.76 完成）→ `ss -lntup` → `docker buildx version` → `docker buildx inspect 2>&1 | head -80` 进行中 → S1 于 15:07:42.62 报 `S1_FAULT_DETECTED OP_ZOMBIE_DETECTED`（0.5 s poll 抓到 Z 态）→ 15:07:43.63 STOP_CONFIRMED。旧 run S03 attempt1 / S05 attempt1 亦各 1 次 `OP_ZOMBIE_DETECTED`（D4 记录；均 op_rc=0，发生在 op 退出瞬间）。
- **候选触发条件（待验证）**：`docker` CLI 调 buildx 插件（docker-buildx 子进程）或 `| head -80` 管道下子进程退出后 parent 回收前的瞬态 Z 态；`ss` 子进程；bash 后台/管道回收时序。S1 poll 0.5 s 命中瞬时 Z 态。
- **v1.3 内只读调查（不改 S1）**：本次 S06 v1.3 attempt 前置核验阶段运行 `docker buildx version` + `docker buildx inspect` 并记录当时 cgroup 状态快照（`g3_s06_precheck_v13.sh` 在 scope 内执行，S1 同时监视——若再命中即如实记录并按失败停），并在 attempt 后复盘 S1 日志时间线；**不改 S1 代码/阈值/轮询**。调查结论写入 v1.3 报告。

## 五、S00–S05 继续有效性（书面说明）

- v1.3 **只改** S06 的执行时限与必要版本化脚本（`g3_build_v13.sh` / `g3_driver_v13.py` / `g3_s06_precheck_v13.sh`）；**未改** S00–S05 的任何输入、输出、安全前置条件：digest（`7daf79…e332`）、commit（`ca483c64…`）、sparse checkout 32 文件、Agent 输入包 12 文件、代理 v1.1.3（SHA 不变）、ALLOW_GIT/REGISTRY allowlist（不变）、S04-early 基线（1 镜像）、S05 reused 判定（不变）、隔离脚本/SHA（不变）。
- 原 v1.2 的 S00–S05 证据只读保留不覆盖不重写；原 S00 `script-hashes.txt`（25 文件）保留原样；新脚本独立文件名、独立 SHA-256（在 v1.3 草案/授权文本/包内记录，并在 S06 前置核验与 03-image/build-v13-precheck 中记录新旧 SHA 对照）。
- S06 前置核验（§三 6 项）在 S06 v1.3 前重新确认预算监控（pid 23164 身份+新鲜度）、Docker Engine、代理身份+监听、隔离、buildx、daemon 资源状态。
- 结论：**S00–S05 在 v1.3 下继续有效**（未触及前五步任何输入/输出/前置）。

## 六、待产出文件（v1.3 草案包，供 GPT 复核 → 冻结 → 用户重新授权）

1. `外部Docker试跑-阶段B-G3-第2题FlagCommand单题任务书-v1.3-草案-20270101.md`（v1.2 FINAL + §一/§二/§三 变更）
2. `G3-v1.3-草案-修订落点对照-20270101.md`
3. `G3-FINAL-v1.3草案-机械一致性检查-20270101.txt`
4. `G3-r3-S06续执行授权文本-草案-20270101.md`（**不继承 v1.2 Gate B 授权**；范围 = v1.3 的 S06 重试 + S06 通过后 S07–S13 续执行，须用户明确语句）
5. 新脚本 3 个：`g3_build_v13.sh`（仅 timeout 840→3540）、`g3_driver_v13.py`（仅 STEPS["06"] 换新脚本）、`g3_s06_precheck_v13.sh`（§三 6 项）；均独立文件名 + 独立 SHA
6. 包 `给GPT-G3v1.3草案-20270101/给GPT/` → GitHub 四层上传 → 用户转 GPT

## 七、待 GPT / 用户确认

1. 时限值：OS 3600 / timeout 3540 是否接受（或给出其他值）？
2. 新脚本 3 个的文件名与设计是否接受（独立文件名+独立 SHA；不改原脚本）？
3. S1 zombie 调查方式（§四）是否满足「保留并调查触发条件」要求？
4. 授权文本范围：v1.3 授权 = 仅 S06 重试，还是 S06 + S07–S13 续执行？（草案按后者起草并标注待确认）
