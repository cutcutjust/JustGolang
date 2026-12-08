# 在 Linux 搭建企业级 Go 开发环境

先把第一个 Go 程序跑起来。接入团队项目时，再做到三件事：大家用同一个 Go 版本、跑同样的检查、不把密钥放进 Git。下面以 Linux 的 Bash 终端为例，Go 装在自己的用户目录，不需要 `sudo`。

## 1. 选对版本和安装包

接手已有项目，优先用项目说明或 CI（自动构建和测试）指定的 Go 版本。`go.mod` 里的 `go` 一行写的是最低版本，不一定是团队实际固定的版本。自己练习，选 [Go 官网下载页](https://go.dev/dl/) 上的最新稳定版。

先在项目目录外试一下 `go version`。如果已经装好了合适的版本，直接跳到第 3 步。需要安装时，用下面这条命令看 CPU 架构：

```bash
uname -m
```

显示 `x86_64` 就选 `linux-amd64`；显示 `aarch64` 就选 `linux-arm64`。其他架构按下载页的说明选。

## 2. 下载、校验并安装

需要 `curl`、`tar` 和 `sha256sum`；做团队开发还需要 Git。如果缺工具，用发行版的软件包管理器安装，或者请管理员帮忙。

把下面的 `goX.Y.Z` 换成下载页上的完整 Go 版本号（保留开头的 `go`），按上一节选择 `go_arch`，再把**对应压缩包那一行**的 SHA256 值填到 `go_sha256`。SHA256 是文件的指纹，用来检查下载到的包是否正确。

```bash
cd "$HOME"
go_release='goX.Y.Z'
go_arch='amd64'
go_sha256='替换为下载页上的 SHA256'
archive="${go_release}.linux-${go_arch}.tar.gz"
install_dir="$HOME/.local/opt/go"

curl -fL -o "$archive" "https://go.dev/dl/$archive" &&
  printf '%s  %s\n' "$go_sha256" "$archive" | sha256sum -c - &&
  mkdir -p "$HOME/.local/opt" &&
  mkdir "$install_dir" &&
  tar -xzf "$archive" -C "$install_dir" --strip-components=1
```

校验通过会显示 `OK`。校验失败或提示安装目录已存在时，先停下检查。升级 Go 时，装到新目录并更新下面的 `PATH`，不要直接覆盖旧安装。

用编辑器打开 `~/.bashrc`，在末尾加这一行，让 Bash 找得到 `go` 命令（只加一次）：

```bash
export PATH="$HOME/.local/opt/go/bin:$PATH"
```

回到终端，加载配置并检查：

```bash
source ~/.bashrc
command -v go
go version
```

能找到 `go` 且版本符合预期就装好了。不需要手动设置 `GOROOT` 或 `GOPATH`。

## 3. 跑通第一个 Go 程序

在自己的用户目录下建一个练习目录，让 Go 生成 `go.mod`（记录模块名、Go 版本和依赖）。已有 `go.mod` 的项目不用再执行 `go mod init`。

```bash
cd "$HOME" && mkdir go-hello && cd go-hello && go mod init example.com/hello
```

在练习目录新建 `main.go`：

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, Go!")
}
```

```bash
go run .
go test ./...
```

第一条会打印 `Hello, Go!`；第二条显示 `[no test files]` 是正常的，因为这个练习还没写测试。

## 4. 接入团队项目

- **编辑器**：用 VS Code 就装官方 Go 扩展。通过 Remote SSH 或 WSL 开发时，把扩展装到 Linux 端。打开命令面板，运行 `Go: Install/Update Tools`，选择 `gopls`（补全与跳转）和 `dlv`（断点调试）；团队有指定版本时，按团队说明安装。
- **版本和检查**：团队成员和 CI 用同一个完整的 Go 版本。改完代码，在项目根目录跑 `go fmt ./...`；提交前跑 `go vet ./...`、`go test ./...` 和 `go build ./...`，CI 也跑后面这三项。
- **依赖和密钥**：把 `go.mod` 和 `go.sum`（如果有）一起提交；私有依赖按团队要求配置代理和认证。不要把密码、令牌或含有密钥的 `.env` 提交到 Git。
- **外部服务**：项目需要数据库、Redis 等服务时，再按项目说明启动，例如用项目提供的 Docker Compose 配置。只学 Go 基础不需要先装这些。

## 常见问题

| 现象 | 怎么检查 |
| --- | --- |
| `go: command not found` | 确认改的是 Linux 端的 `~/.bashrc`，再执行 `source ~/.bashrc`。 |
| `go version` 显示旧版本 | 用 `type -a go` 看有没有多个 Go，确认新版本的 `bin` 目录在 `PATH` 前面。 |
| 下载失败或校验不通过 | 检查网络、文件名和 SHA256 是否对应；公司网络里用批准的下载渠道，不要跳过校验。 |
