# RelAtom CSF

中文 | [English](README.md)

RelAtom CSF 是用于处理原子结构计算中配置态函数（CSF）数据的 Rust 库和命令行工具。
它可以从参考组态和活性空间生成 CSF，导入和导出文本文件，并支持筛选、按对称性分块和基组匹配。

`relatom-csf` 发行包包含 `relatom_csf` Python 包和原生命令 `rcsfs`。
V3 格式以 Parquet 保存 CSF 行，配套 TOML 头文件记录轨道表、电子数和对称性块。

## 下载与构建

发行文件见 [GitHub Releases](https://github.com/YenochQin/relatom-csf/releases)。
要构建当前源码，可浅克隆 `main` 分支。

```fish
git clone --depth 1 --branch main https://github.com/YenochQin/relatom-csf.git
and cd relatom-csf
```

源码构建见[开发指南](docs/development.md)。
安装、常用 `rcsfs` 命令和 Python 示例见[使用指南](docs/relatom-csf-usage.md)。

| 位置 | 内容 |
| --- | --- |
| [使用指南](docs/relatom-csf-usage.md) | 生成、导入、筛选、拆分和导出 CSF 数据。 |
| [V3 CSF 文件格式](docs/CSF_DESCRIPTOR_GUIDE.md) | Parquet 列、TOML 字段、文件绑定和行顺序。 |
| [开发指南](docs/development.md)与[发布指南](docs/releasing.md) | 源码构建、测试和打包。 |
| [`src/`](src/) 与 [`relatom_csf/`](relatom_csf/) | Rust 实现和 Python API。 |
| [`examples/`](examples/) 与 [`tests/`](tests/) | 示例、样例数据和测试。 |

本仓库采用 [MIT 许可证](LICENSE)。
