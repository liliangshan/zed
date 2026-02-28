# Zed 跨平台打包指南

本指南介绍如何在不同操作系统上打包 Zed 编辑器。

## 目录

- [Linux 构建](#linux-构建)
- [macOS 构建](#macos-构建)
- [Windows 构建](#windows-构建)
- [注意事项](#注意事项)

---

## Linux 构建

### 环境要求

- Ubuntu 20.04+ 或其他主流 Linux 发行版
- Rust 1.70+
- CMake
- GCC/G++

### 构建步骤

```bash
# 1. 安装依赖
sudo apt update
sudo apt install -y build-essential cmake libssl-dev pkg-config

# 2. 克隆仓库
git clone https://github.com/zed-industries/zed.git
cd zed

# 3. 安装 Rust（如果未安装）
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env

# 4. 构建 release 版本
cargo build --release

# 5. 可执行文件位置
# target/release/zed
```

### 生成安装包

```bash
# 使用 cargo-deb 生成 Debian 包
cargo install cargo-deb

# 先编译 release 版本
cargo build --release

# 方式一：直接打包（需要添加 metadata 配置）
cargo deb --no-build -p zed

# 方式二：手动创建 deb 包
# 1. 创建 deb 目录结构
mkdir -p target/debian/zed/usr/bin
cp target/release/zed target/debian/zed/usr/bin/

# 2. 创建 control 文件
mkdir -p target/debian/zed/DEBIAN
cat > target/debian/zed/DEBIAN/control << 'EOF'
Package: zed
Version: 0.225.9
Section: editors
Priority: optional
Architecture: amd64
Depends: libc6, libasound2, libssl3
Maintainer: Zed Team <hi@zed.dev>
Description: The fast, collaborative code editor.
EOF

# 3. 构建 deb 包
dpkg-deb --build target/debian/zed

# 生成的 .deb 文件位于 target/debian/zed.deb
```

---

## macOS 构建

### 环境要求

- macOS 11.0 (Big Sur) 或更高版本
- Xcode 15+
- Rust 1.70+

### 构建步骤

```bash
# 1. 安装 Xcode Command Line Tools
xcode-select --install

# 2. 安装 Rust（如果未安装）
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env

# 3. 克隆仓库
git clone https://github.com/zed-industries/zed.git
cd zed

# 4. 构建 release 版本
cargo build --release

# 5. 可执行文件位置
# target/release/zed
```

### 生成 .app 应用程序

```bash
# 安装 cargo-bundle
cargo install cargo-bundle

# 打包为 .app
cargo bundle --release --bundle-type app

# 生成的 .app 文件位于 target/release/bundle/
```

### 生成 .dmg 安装包

```bash
# 使用 create-dmg 工具
brew install create-dmg

# 创建 DMG
create-dmg \
  --volname "Zed" \
  --window-pos 200 120 \
  --window-size 600 400 \
  --icon-size 100 \
  --icon "Zed.app" 150 185 \
  --app-drop-link 450 185 \
  "Zed.dmg" \
  /path/to/Zed.app
```

---

## Windows 构建

### 环境要求

- Windows 10/11
- Visual Studio 2022 或 Build Tools for Visual Studio 2022
- Rust 1.70+
- CMake 3.15+

### 构建步骤

```powershell
# 1. 安装 Visual Studio Build Tools
# 下载地址: https://visualstudio.microsoft.com/visual-cpp-build-tools/
# 确保安装 "Desktop development with C++" 工作负载

# 2. 安装 Rust（如果未安装）
# 下载地址: https://rustup.rs/
# 或使用 winget
winget install Rustlang.Rust.MSVC

# 3. 克隆仓库
git clone https://github.com/zed-industries/zed.git
cd zed

# 4. 设置 MSVC 环境
# 在 "x64 Native Tools Command Prompt for VS 2022" 中运行
# 或在 PowerShell 中运行
$env:PATH += ";C:\Program Files\Microsoft Visual Studio\2022\BuildTools\VC\Tools\MSVC\*\bin\Hostx64\x64"

# 5. 构建 release 版本
cargo build --release

# 6. 可执行文件位置
# target\release\zed.exe
```

### 生成安装包

```powershell
# 安装 cargo-wix 生成 MSI 安装包
cargo install cargo-wix

# 生成 MSI
cargo wix --release

# 生成的 MSI 文件位于 target\wix\
```

或使用 NSIS：

```powershell
# 安装 cargo-nsis
cargo install cargo-nsis

# 生成 NSIS 安装包
cargo nsis --release

# 生成的 .exe 安装包位于 target\nsis\
```

---

## 交叉编译

### Linux 交叉编译到 Windows

```bash
# 安装 Windows 目标
rustup target add x86_64-pc-windows-gnu

# 安装 mingw-w64
sudo apt install -y mingw-w64

# 编译
cargo build --release --target x86_64-pc-windows-gnu
```

### macOS 交叉编译到 Linux

```bash
# 安装 Linux 目标
rustup target add x86_64-unknown-linux-gnu

# 安装 x86_64-linux-gnu 工具链
brew tap messense/macos-cross-toolchains
brew install x86_64-linux-gnu-gcc

# 编译
cargo build --release --target x86_64-unknown-linux-gnu
```

---

## 注意事项

### 1. GPU 要求

- Zed 需要支持 Vulkan 或 Metal 的 GPU
- 软渲染模式可用但性能较差

### 2. 依赖项

- Linux: `libasound2-dev`, `libssl-dev`, `pkg-config`
- macOS: Xcode Command Line Tools
- Windows: Visual Studio Build Tools

### 3. 构建时间

- 首次构建可能需要 30-60 分钟（取决于硬件）
- 后续增量构建通常需要 5-15 分钟

### 4. 签名和公证

- macOS 分发需要代码签名和公证
- Windows 分发建议进行代码签名

---

## 故障排除

### Linux

```bash
# 缺少依赖
sudo apt install -y libasound2-dev libssl-dev pkg-config libxkbcommon-dev libxcb1-dev

# 编译错误
cargo clean
cargo build --release
```

### macOS

```bash
# 签名问题
codesign --force --deep --sign - Zed.app

# Notarization 问题
xcrun notarytool submit Zed.app --apple-id YOUR_EMAIL --password YOUR_PASSWORD --team-id YOUR_TEAM_ID
```

### Windows

```bash
# MSVC 工具链问题
rustup default stable
rustup update

# 链接器错误
cargo clean
cargo build --release -vv  # 查看详细错误
```

---

## 相关链接

- [Zed 官方仓库](https://github.com/zed-industries/zed)
- [Rust 安装](https://rustup.rs/)
- [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)
- [cargo-bundle 文档](https://github.com/burtonageo/cargo-bundle)
- [cargo-wix 文档](https://github.com/vmware-labs/cargo-wix)
```

```/home/lls/zed/zed-0.225.9/BUILD.md