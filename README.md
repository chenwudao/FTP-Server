# FTP Server · 基于 ACE Reactor 的 FTP 服务器

[中文](#zh) · [English](#english)

A C++11 implementation of a subset of FTP. Follow a command from the ACE Reactor through a handler to the passive data connection.

<a id="zh"></a>


一个用 C++11 编写的 FTP 协议学习项目。服务器通过 ACE Reactor 分发控制连接上的事件，将命令交给独立的处理类，并使用被动模式数据连接传输目录列表和文件。当前实现覆盖 RFC 959 的一部分命令。

**适用范围**　建议在隔离的本地测试环境中使用。当前未实现 FTPS。请使用专用测试目录和临时测试账户，避免使用真实凭据或敏感文件。

## 先构建和测试

在 Debian / Ubuntu 环境中安装编译工具、Git、CMake 和 ACE 开发库。测试配置通过 CMake 的 `FetchContent_MakeAvailable` 获取 Google Test 1.12.1，首次配置需要能够访问其源码。建议使用支持该命令的新版 CMake。

```bash
sudo apt install build-essential git cmake libace-dev
git clone https://github.com/chenwudao/FTP-Server.git
cd FTP-Server
cmake -S . -B out
cmake --build out --parallel
./out/bin/ftpd -h
./out/bin/ftpd_test --gtest_list_tests
```

仓库已有 `build/` 构建产物。使用新的 `out/` 可避免沿用其他机器的 CMake 缓存。上面最后两条命令分别显示服务器帮助和测试列表，不会启动监听服务。

### 测试范围

[基础测试](tests/test_main.cpp) 检查响应结构、认证状态和传输模式。[命令测试](tests/CommandTests.cpp) 使用模拟连接检查认证、目录、文件和退出命令。

下面的示例在新建的临时工作目录执行测试，避免与已有的 `test_data_root_cmd` 同名目录冲突。命令测试结束时会清理该子目录。

```bash
test_bin="$PWD/out/bin/ftpd_test"
test_dir="$(mktemp -d /tmp/ftpd-tests.XXXXXXXX)" && (
  cd "$test_dir" && "$test_bin"
)
```

### 生成 API 文档

可选安装 Doxygen 和 Graphviz。若首次配置时没有检测到 Doxygen，需要重新配置以生成 `doc` 目标。

```bash
sudo apt install doxygen graphviz
cmake -S . -B out
cmake --build out --target doc
```

文档入口为 `docs/doxygen/html/index.html`。输入目录和输出选项见 [Doxyfile](docs/Doxyfile)。

## 支持的命令

| 功能 | 协议命令 | 实现 |
| --- | --- | --- |
| 身份认证 | `USER`、`PASS` | [AuthCommands](src/commands/AuthCommands.cpp) |
| 当前目录与目录管理 | `PWD`、`CWD`、`MKD`、`RMD` | [DirectoryCommands](src/commands/DirectoryCommands.cpp) |
| 文件管理与传输类型 | `DELE`、`SIZE`、`TYPE A`、`TYPE I` | [FileCommands](src/commands/FileCommands.cpp) |
| 被动连接、列目录、上传与下载 | `PASV`、`LIST`、`STOR`、`RETR` | [TransferCommands](src/commands/TransferCommands.cpp) |
| 退出 | `QUIT` | [MiscCommands](src/commands/MiscCommands.cpp) |

## 本地配置与客户端

[程序入口](src/main.cpp) 支持以下选项。

| 参数 | 用途 |
| --- | --- |
| `-p <port>` | 设置监听端口，默认 21。测试时可选择未占用的非特权端口，如 2121 |
| `-r <root_dir>` | 设置文件服务根目录，默认是进程当前目录。建议显式指定空的测试目录 |
| `-u <passwd_file>` | 从指定文件加载用户。文件每行采用 `用户名:口令` 格式，请放在服务根目录和版本库之外 |
| `-h` | 打印帮助后退出 |

在隔离测试环境中，用支持被动模式的客户端连接本机测试端口。以 FileZilla 为例，选择 FTP 和被动传输模式。命令行客户端的 `pwd`、`cd`、`binary`、`ls`、`get`、`put` 分别对应查询路径、切换目录、二进制传输、列目录、下载和上传。不同客户端还可能发送上表以外的扩展命令。

## 源码阅读路线

1. [FTPServer](src/FTPServer.cpp) 管理服务器生命周期和账户加载。
2. [FTPConnection](src/FTPConnection.cpp) 注册命令并分发控制请求。新增命令时可先阅读 [ICommand](include/ftpd/ICommand.h)。
3. [FileSystem](src/FileSystem.cpp) 处理工作目录与文件路径。[DataConnection](src/DataConnection.cpp) 管理被动数据连接。
4. [构建配置](src/CMakeLists.txt) 将实现打包为 `ftpd_lib`，供主程序和[测试目标](tests/CMakeLists.txt)复用。

## 下一步工作

- [ ] 补齐被动模式数据传输及其他命令的测试
- [ ] 增加日志系统
- [ ] 将数据传输中的阻塞等待改为异步处理
- [ ] 添加配额和限速功能
- [ ] 支持 TLS/SSL（FTPS）
- [ ] 添加 CI/CD 配置

## 许可证

待添加。

## 作者

ftpd team - 2026


<a id="english"></a>

## English

### Build and inspect

On Debian or Ubuntu, use a recent CMake with `FetchContent_MakeAvailable`. The first configuration fetches Google Test 1.12.1. Build in `out/` to avoid reusing the checked-in build cache.

```bash
sudo apt install build-essential git cmake libace-dev
git clone https://github.com/chenwudao/FTP-Server.git
cd FTP-Server
cmake -S . -B out
cmake --build out --parallel
./out/bin/ftpd -h
./out/bin/ftpd_test --gtest_list_tests
```

The last two commands print help and list tests without opening a listener. Run the tests from a fresh temporary directory because the command tests remove their `test_data_root_cmd` subdirectory during cleanup.

```bash
test_bin="$PWD/out/bin/ftpd_test"
test_dir="$(mktemp -d /tmp/ftpd-tests.XXXXXXXX)" && (
  cd "$test_dir" && "$test_bin"
)
```

[Core tests](tests/test_main.cpp) cover responses, authentication state and transfer modes. [Command tests](tests/CommandTests.cpp) exercise handlers with a mock connection. A passing run does not check a complete passive transfer between two network peers.

### Follow a request

[FTPServer](src/FTPServer.cpp) manages the server and loads accounts. [FTPConnection](src/FTPConnection.cpp) dispatches each command to an [ICommand](include/ftpd/ICommand.h) implementation. [FileSystem](src/FileSystem.cpp) resolves paths and [DataConnection](src/DataConnection.cpp) manages the passive channel.

| Handler | Commands |
| --- | --- |
| [Authentication](src/commands/AuthCommands.cpp) | USER, PASS |
| [Directories](src/commands/DirectoryCommands.cpp) | PWD, CWD, MKD, RMD |
| [Files](src/commands/FileCommands.cpp) | DELE, SIZE, TYPE A, TYPE I |
| [Transfers](src/commands/TransferCommands.cpp) | PASV, LIST, STOR, RETR |
| [Session](src/commands/MiscCommands.cpp) | QUIT |

### Local testing only

FTPS is unimplemented. Use an isolated machine, disposable accounts and a passive-mode client. In [main.cpp](src/main.cpp), `-p` selects the port (default 21), `-r` selects a dedicated empty root (default current directory), and `-u` loads a `username:password` file. Keep that file outside both the repository and served directory.

Install Doxygen and Graphviz for the optional HTML reference.

```bash
sudo apt install doxygen graphviz
cmake -S . -B out
cmake --build out --target doc
```

Open `docs/doxygen/html/index.html`. Future work includes asynchronous transfers, logging, quotas, TLS and CI. A license has yet to be added.

[返回中文](#zh)
