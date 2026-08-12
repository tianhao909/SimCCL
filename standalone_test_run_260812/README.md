# SimCCL Standalone `run_all.sh` — 保留全部 detailed_flows 的一次实测归档

本目录记录一次 `SimCCL/scripts/run_all.sh` 的完整执行结果，**额外保留了每个通过用例的 `ncclFlowModel_detailed_flows.csv`**（原脚本因为共享临时目录会覆盖 + 结束时删除，默认只留一份 summary CSV）。

> ⚠️ 本目录只是一次调试/演示用的**运行记录**，**不代表 SimCCL 官方脚本行为的变更**。原始 `SimCCL/scripts/run_all.sh` 未做任何提交式改动；本目录内 [`scripts/run_all_keep_flows.sh`](scripts/run_all_keep_flows.sh) 是本次运行时临时打的补丁版本。

---

## 目录结构

```
standalone_test_run_260812/
├── README.md                            # 本文件
├── scripts/
│   └── run_all_keep_flows.sh            # 打补丁的临时脚本（相对原脚本仅两处改动）
└── results/
    ├── standalone_test_summary.csv      # 56 行汇总（含表头 = 57 行）
    └── detailed/                        # 52 个 valid 用例各自的 detailed_flows CSV
        ├── 001_valid-1n8g_AllReduce_524288_nR8_nN1_gpn8.csv
        ├── 002_valid-1n8g_AllReduce_1048576_nR8_nN1_gpn8.csv
        ├── ...
        └── 052_valid-2n2g_ReduceScatter_67108864_nR4_nN2_gpn2.csv
```

---

## 与原 `run_all.sh` 的差异（临时补丁）

补丁只改两处，不改测试用例、不改判定逻辑：

1. **改结果输出目录**（避免覆盖 `SimCCL/results/standalone_test_summary.csv`）：
   ```
   -RESULTS_DIR="$(cd "$(dirname "$0")" && pwd)/../results"
   +RESULTS_DIR="/workspace/env/simccl_run_all_keepflows-YYYYMMDD-HHMM"
   ```
2. **在 `if [ -f "$CSV_OUT" ]; then ... fi` 块内加一行归档**（保留每个 case 的 detailed CSV）：
   ```
      PROTO=$(tail -1 "$CSV_OUT" | cut -d',' -f5 | head -1)
   +  mkdir -p "$RESULTS_DIR/detailed" && cp "$CSV_OUT" \
   +    "$RESULTS_DIR/detailed/$(printf "%03d" $TID)_${CAT}_${OP}_${SIZE}_nR${NR}_nN${NN}_gpn${GPN}.csv"
   ```

---

## 使用说明（可复现）

### 前置条件

- 一个 Ubuntu 24.04 / glibc ≥ 2.38 环境（本次用 `nvcr.io/nvidia/pytorch:26.04-py3` 容器）
- 已构建好的 `SimCCL/src/build/simccl-standalone` 二进制（本次直接复用 A 树里的既有产物）

> 宿主机 CentOS 7 的 glibc 2.17 跑不了这个二进制，需要容器隔离。

### 运行

```bash
# 假设脚本、二进制都在容器可见路径
bash scripts/run_all_keep_flows.sh /path/to/SimCCL/src/build/simccl-standalone
```

**注意**：必须**显式传 binary 绝对路径作为第一个参数**——脚本里的默认相对路径 `$(dirname "$0")/../src/build/simccl-standalone` 在补丁版被拷出原目录后会解析成不存在的路径。这不是补丁引入的问题，原脚本从其他位置直接调用也一样。

### 参数与用例覆盖

脚本内 56 个用例（4 个 op × 5 个 size × 5 类拓扑 + 4 个负样本），来自 `SimCCL/docs/CN/getting_started/quickstart.md` L129 描述：

| 类别 | 覆盖 op | size 范围 | 组合数 | 预期 |
|---|---|---|---|---|
| `valid-1n8g` | AllReduce/AllGather/ReduceScatter/AlltoAll | 512KB ~ 64MB (5 档) | 20 | PASS |
| `valid-2n8g` | 同上 | 512KB / 4MB / 64MB (3 档) | 12 | PASS |
| `valid-2n1g-PAT` | 同上 | 512KB / 4MB / 64MB (3 档) | 12 | PASS |
| `valid-1n4g` | AllReduce/AllGather | 1MB / 16MB | 4 | PASS |
| `valid-2n2g` | AllGather/ReduceScatter | 4MB / 64MB | 4 | PASS |
| `invalid-*` | 参数不一致 / 缺 `--op` | — | 4 | EXPECTED_FAIL |

---

## 结果说明（本次运行）

### 环境

| 字段 | 值 |
|---|---|
| OS | Ubuntu 24.04.4 LTS |
| Compiler | GCC 13.3.0 |
| 容器镜像 | `nvcr.io/nvidia/pytorch:26.04-py3` |
| Binary | `SimCCL/src/build/simccl-standalone` （glibc ≥ 2.38 依赖） |
| Mock 版本 | v2.30 |
| 运行时刻 | 2026-08-12 |

### 汇总

```
Results: PASS=56 FAIL=0 TOTAL=56
```

- **52 个 valid case → 全部 `PASS`**（`exit=0`，产出 detailed_flows CSV）
- **4 个 invalid case → 全部 `EXPECTED_FAIL`**（`exit=1`，无 CSV 产出，符合预期）
- 无 `UNEXPECTED_PASS` / 无真实 `FAIL`

### `standalone_test_summary.csv` 字段

| 列名 | 说明 |
|---|---|
| `test_id` | 1-56 |
| `category` | valid-* / invalid-* |
| `op` | AllReduce / AllGather / ReduceScatter / AlltoAll |
| `size` | payload bytes |
| `nRanks` / `nNodes` / `gpus_per_node` | 拓扑参数 |
| `gpu_type` | H20（本次固定） |
| `mock_version` | v2.30 |
| `exit_code` | binary 退出码 |
| `csv_lines` | 该 case 生成的 detailed_flows CSV 行数（含表头） |
| `algo_field` / `proto_field` | detailed CSV 最后一行的 `algorithm` / `protocol` 字段 |
| `status` | PASS / EXPECTED_FAIL / FAIL / UNEXPECTED_PASS |

### `results/detailed/<test_id>_<category>_<op>_<size>_nR<nRanks>_nN<nNodes>_gpn<gpus_per_node>.csv`

即 `ncclFlowModel_detailed_flows.csv`，字段（15 列，含表头）：

```
collective,op,data_size,algorithm,protocol,channel_id,flow_id,src,dest,flow_size,chunk_id,chunk_count,conn_type,parent_flow_ids,prev_flow_ids
```

行数随拓扑差异明显：
- 1 节点 8 GPU AllReduce ≈ 897 flows
- 2 节点 8 GPU / 2 节点 1 GPU / 2 节点 2 GPU ≈ 5–49 flows（视 chunk 划分）

---

## 参考

- `SimCCL/README.md`
- `SimCCL/docs/getting_started/quickstart.md`
- `SimCCL/docs/CN/getting_started/quickstart.md`（L118-130 `bash scripts/run_all.sh` 测试段落）
