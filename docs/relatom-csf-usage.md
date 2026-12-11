# RelAtom CSF 使用指南

用 `rcsfs` 生成或导入 CSF 数据，再按计算需要筛选、拆分或恢复为文本。
Python 脚本可以通过 `relatom_csf` 完成同样的数据处理。

## 安装

处理本文所用的 TOML 头文件需使用 RelAtom CSF 4.3.3 或更新的 4.x 版本。
可从包索引安装满足该条件的发行版。Python 包需要 Python 3.15 或更新版本，
安装后同时提供 `relatom_csf` 和 `rcsfs`。

```fish
python -m pip install 'relatom-csf>=4.3.3,<5'
```

从源码安装时，在 `relatom-csf/` 目录中用 uv 创建该仓库自己的环境。
源码构建需要 Rust 工具链和平台链接器。

```fish
uv sync --python 3.15 --no-editable
source .venv/bin/activate.fish
```

已有 RelAtom Workflows 环境时，从 `relatom-workflows/` 将配套源码装入共享环境。

```fish
uv pip install --python .venv/bin/python --no-deps --reinstall ../relatom-csf
source .venv/bin/activate.fish
```

安装后用 `rcsfs --version` 确认正在使用的版本。下面的命令在计算目录中运行，
文件名及相对路径以该目录为准。

## 生成 CSF

用 `rcsfs csfsgenerate init-config` 创建带注释的 `rcsfs.toml`，再填写生成参数。
下面的氦原子示例以 `1s²` 为参考，允许最多两个电子激发到最高为 `3s` 的
活性轨道，并只生成总 `J=0` 的 CSF。

```toml
conf = "helium"

[csfsgenerate]
inactive_core = 0
reference_configuration = ["1s(2,*)"]
active_space = "3s"
j_min = 0
j_max = 0
excitations = 2
```

`j_min` 和 `j_max` 填物理 `2J`。在这个例子中，`inactive_core = 0` 表示
没有指定不参与激发的闭核，两个 `1s` 电子都属于参考组态。

```fish
rcsfs -c rcsfs.toml
rcsfs info helium_desc.parquet --json
```

生成结果为 `helium_desc.parquet` 和 `helium_header.toml`。在 `[csfsgenerate]` 中加入
活性空间层号 `as` 后，默认文件名为 `{conf}_as{as}raw_desc.parquet` 和对应的
`{conf}_as{as}raw_header.toml`。用配置项 `output` 或 `--output` 指定 Parquet 文件名。

生成默认使用磁盘模式。对大基组，可先用
`rcsfs csfsgenerate -c rcsfs.toml --estimate-only` 查看生成规模和磁盘需求。
已有生成交互记录时，可用 `rcsfs csfsgenerate --transcript input.rcsfgenerate`。

## 导入、查看和恢复

已有 CSF 文本时，用 `convert` 生成匹配的 Parquet 和 TOML 文件。

```fish
rcsfs convert input.c basis_desc.parquet
rcsfs info basis_desc.parquet --json
rcsfs restore-csfs --descriptors basis_desc.parquet --header basis_header.toml --output basis.c
```

`name_desc.parquet` 和 `name_descriptors.parquet` 的配套头均为
`name_header.toml`。移动或复制基组时，将两个文件一起处理。
`[csf_info]` 保存有序的 `inactive_core`、`peel_subshells` 和包含闭核的总电子数
`electron_count`，`[block_info]` 记录各对称性块的行范围。
TOML 首行的 `csf_sha256` 绑定整个 Parquet，Parquet 中的 `source_header_sha256`
绑定首行之后的 TOML 原始字节。用原始 CSF 文本或生成输入重建旧格式文件对。

下面从氦原子示例中选取第 0 条 CSF 作为零阶参考。`--indices` 采用零基行号，
多个行号须唯一且递增。

```fish
rcsfs restore-csfs --descriptors helium_desc.parquet --header helium_header.toml \
    --indices 0 --output reference.c
rcsfs convert reference.c reference_desc.parquet
```

## 划分零阶空间、筛选和分块

```fish
rcsfs zero-first reference_desc.parquet helium_desc.parquet ordered_desc.parquet --json
rcsfs interacting reference_desc.parquet helium_desc.parquet --output filtered_desc.parquet --json
rcsfs jsplit ordered_desc.parquet --prefix block
```

- `zero-first` 在每个显式对称性块内先写参考 CSF，再按完整基组的顺序追加其余 CSF。
  配套头文件的 `[block_info].zero_order_counts` 记录各块开头的零阶 CSF 数。
- `interacting` 保留参考 CSF 和通过占据数结构上界筛选的候选 CSF。
  该上界可能保留完整角代数筛选会排除的候选。
- `jsplit` 将各显式对称性块分别写出为 Parquet 和 TOML 文件对。

## 按活性空间分层并匹配

将相互嵌套的活性空间按从小到大的顺序交给同一次 `csfs-split`，
并把最大空间也列为一个输出。每块在新层中的开头保留上一层的全部 CSF 和顺序，
然后按源文件顺序追加本层新增的 CSF。

```fish
rcsfs csfs-split helium_desc.parquet --header helium_header.toml \
    --space AS0=1s --space AS1=2s --space AS2=3s
rcsfs match-csfs helium_as1raw_desc.parquet helium_as2raw_desc.parquet \
    --manifest helium_as2raw_desc.lbl-prefix.json --json
```

当前目录的 `rcsfs.toml` 设置了 `conf = "helium"`，因此各层按
`helium_as{as}raw_desc.parquet` 命名，并各有一个配套 TOML。
清单 `helium_as2raw_desc.lbl-prefix.json` 记录各层文件摘要与每块的前缀行数。
未设置 `conf` 时，可用 `--prefix` 为层标记加上文件名前缀。
`match-csfs` 使用清单验证相邻两层的块和前缀对应关系。匹配独立基组时省略
`--manifest`，程序会按完整 CSF 行匹配。

## Python 读取、筛选和导出

以下代码从已经生成的氦基组中选取第 0 条 CSF，并将选取结果导出为文本。

```python
from pathlib import Path

from relatom_csf import (
    descriptor_header_path,
    read_csfs,
    restore_csfs_from_descriptors,
    select_csfs,
)

basis = Path("helium_desc.parquet")
header, rows = read_csfs(basis, include_block_id=True)
print(header["csf_info"]["peel_subshells"])
print(rows.select("idx", "block_id").head())

subset = Path("selected_desc.parquet")
select_csfs(basis, subset, [0])
restore_csfs_from_descriptors(
    subset, descriptor_header_path(subset), Path("selected.c")
)
```

`read_csfs` 返回头文件数据和 Polars DataFrame。`idx` 是源文件的零基行号，
`block_id` 是可选的零基块号。用 `include_coupling_signature=True` 可同时读取耦合签名。
`select_csfs` 接受唯一且递增的源行号。用 `convert_csfs` 导入文本，
或用 `generate_csfs_from_transcript` 从生成记录直接写出基组。

## 交给 RelAtom Workflows

把完整基组的 Parquet 和配套 TOML 一起放到计算目录。
在 Workflows 的 `config.toml` 中填写完整基组的 Parquet 文件名。

```toml
[target]
conf = "helium"
full_CSFs_set_file = "helium_desc.parquet"
```

同一 ML 流程处理一个总 `J`，生成完整基组时将 `j_min` 和 `j_max`
设为相同的 `2J` 值。需要使用已有种子时，将它转换为配套文件，并在
`target.presampled_csfs_file` 指定种子的 Parquet 文件名。
