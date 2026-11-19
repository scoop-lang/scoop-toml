# scoop-toml

输出与设计文档使用中文，源码标识符和源码注释使用英文。

- 本仓库是普通 Scoop library Cone，package 为 `scoop.toml`。
- 先阅读 `docs/SPEC.md`；语法依据 TOML v1.1.0，不接受 1.0 子集替代。
- 复用 `ValueEncoder` / `ValueDecoder` 和 `scoop.codec` 生成器，不建立另一套派生机制。
- 普通行为放在 `tests/` 的 `scoop.test` 测试；外部一致性验收使用官方 toml-test。
- 每批变更先 `scoop fmt .`，再 `scoop check . --tests --release`，最后运行测试。
- 仅本地验证；不自动构建编译器、系统库或执行跨平台验收。
- 只保留精简验收结果，原始日志放在仓库外。
