# agent-wechat · MIPS64 (big-endian) 构建仓库

在 GitHub Actions（x86_64 runner）上把 [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat)
的 native client（`wx`，Rust 工作区 `packages/native-client-rust`）交叉编译为
**Linux mips64 大端** 二进制，供 UOS mips64 设备使用。

上游 CI 只出 x64/arm64，mips64 用本仓库补齐。

## 产物

每次手动触发（Actions → `Native · MIPS64 (BE)` → Run workflow，可指定 `ref` 分支/tag）后出两个 artifact：

| artifact | 链接方式 | 适用 UOS |
|---|---|---|
| `wx-mips64-dynamic` | 动态 glibc 2.36（Debian bookworm cross 产物） | `ldd --version` ≥ 2.36 的版本（较新的 UOS，如 1050/1060） |
| `wx-mips64-static` | 全静态（glibc 静态 + vendored OpenSSL/sqlcipher/zstd/opus 静态） | 任何 UOS 版本，含 V20（glibc 2.24） |

在 UOS 上确认该拿哪个：

```bash
ldd --version | head -1      # 低于 2.36 就用 static
uname -m                    # 必须是 mips64（大端）。若是 mips64el 见下面"小端"
```

## 工作原理

- 构建基底：`rust:1.93.1-bookworm` 容器（rustup 预装，与上游 CI 同款 rust 版本；Debian 基底保证交叉包名/路径稳定）
  - 交叉编译器 `mips64-linux-gnuabi64-gcc`（`gcc-mips64-linux-gnuabi64` 包）
  - glibc dev/runtime：`libc6-{dev,}-mips64-cross`（2.36，位于 `/usr/mips64-linux-gnuabi64/`）
  - 冒烟测试：`qemu-user` 用户态模拟跑 `wx --version`
- Rust：`rust:1.93.1-bookworm` 镜像（与上游 CI 同款）；**上游钉的 1.93.1 发布清单里已无
  mips 系列的预编译 rust-std**（1.90–1.93 与当前 stable 均如此，已逐版核实），
  所以用 `rustup component add rust-src` + `RUSTC_BOOTSTRAP=1` +
  `-Z build-std=std,core,alloc,panic_unwind,std_detect` 从源码编译 mips64 的 std
- C 依赖全部走交叉 gcc：bundled sqlcipher、vendored OpenSSL（3.6.3，`OPENSSL_NO_ASM=1`
  走纯 C 路径，规避 BE mips64 汇编问题）、zstd、opus
- static 变体额外传 `-static -Wl,--no-dynamic-linker -Wl,-E -Wl,--allow-multiple-definition`
  （静态 glibc 标准配方）

## 已知限制 / 风险

1. **OpenSSL 大端 mips64 无汇编优化**（性能损失可接受；如需优化再手动验证 asm 路径）。
2. 动态版若 UOS 的 glibc < 2.36 会报 `GLIBC_x.xx not found` —— 直接用 static 版。
3. 只构建 native client；Tauri 桌面端（WebKitGTK）不在 mips64 支持范围内。
4. 上游若换 OpenSSL 版本或新增 C 依赖，workflow 可能需要微调环境变量。

## 小端 (mips64el) 设备

把 workflow 里的 `TARGET`/包名换成小端组合即可（bookworm 同样有这些包）：

```
TARGET: mips64el-unknown-linux-gnuabi64
gcc-mips64el-linux-gnuabi64  g++-mips64el-linux-gnuabi64
libc6-dev-mips64el-cross     libc6-mips64el-cross
编译器: mips64el-linux-gnuabi64-gcc, sysroot /usr/mips64el-linux-gnuabi64/
```

## 目录

```
.github/workflows/build-mips64.yml   # 唯一构建 workflow（workflow_dispatch 手动触发）
README.md
```
