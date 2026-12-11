# RelAtom CSF

[中文](README.zh-CN.md) | English

RelAtom CSF is a Rust library and command-line tool for configuration state
function (CSF) data used in atomic structure calculations. It generates CSFs
from reference configurations and active spaces, imports and exports text
files, and supports selection, symmetry-block splitting, and basis matching.

The `relatom-csf` distribution includes the `relatom_csf` Python package and the
native `rcsfs` command. V3 stores the CSF rows in Parquet with a companion TOML
header that records the orbital tables, electron count, and symmetry blocks.

## Download and build

Get release assets from [GitHub Releases](https://github.com/YenochQin/relatom-csf/releases).
To build from the current source, clone the `main` branch.

```fish
git clone --depth 1 --branch main https://github.com/YenochQin/relatom-csf.git
and cd relatom-csf
```

Follow the [development guide](docs/development.md) to build from source. The
[usage guide](docs/relatom-csf-usage.md) is in Chinese and covers installation,
common `rcsfs` commands, and Python examples.

| Location | Contents |
| --- | --- |
| [Usage guide](docs/relatom-csf-usage.md) | Generate, import, select, split, and export CSF data. |
| [V3 CSF file format](docs/CSF_DESCRIPTOR_GUIDE.md) | Parquet columns, TOML fields, file binding, and row order. |
| [Development guide](docs/development.md) and [release guide](docs/releasing.md) | Source builds, tests, and package preparation. |
| [`src/`](src/) and [`relatom_csf/`](relatom_csf/) | Rust implementation and Python API. |
| [`examples/`](examples/) and [`tests/`](tests/) | Examples, fixtures, and tests. |

Distributed under the [MIT License](LICENSE).
