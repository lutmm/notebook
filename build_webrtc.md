# Ubuntu 22.04 下编译 Chromium M115 WebRTC（ARM64 / x86_64）

本文整理 WebRTC M115 在 Ubuntu 22.04
环境下的源码获取、分支切换、依赖同步、sysroot 安装和编译流程，并保留
x86_64 与 ARM64 的 GN 配置参考。

> **说明**
>
> -   `depot_tools`、WebRTC 源码和编译输出目录请根据实际环境调整。
> -   下文中的 `branch-heads/5359`
>     是原始记录中的分支示例；正式编译前请通过 Chromium Dash 核对目标
>     M115 版本对应的分支。
> -   GN 参数会随 Chromium/WebRTC
>     版本变化。原始配置中有若干疑似拼写或语法问题，已在"配置检查"一节列出，不应未经验证直接照搬。

------------------------------------------------------------------------

## 1. 环境准备

### 1.1 安装 depot_tools

``` bash
git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
```

将 `depot_tools` 加入 `PATH`。在 WebRTC 源码目录的上级目录执行：

``` bash
export PATH="$PATH:$(realpath depot_tools)"
```

也可以使用绝对路径，例如：

``` bash
export PATH="$PATH:/home/qiuhui/work/open_source/webrtc_src/depot_tools"
```

建议将环境变量写入 `~/.bashrc`，使其在后续终端中持续生效：

``` bash
echo 'export PATH="$PATH:/home/qiuhui/work/open_source/webrtc_src/depot_tools"' >> ~/.bashrc
source ~/.bashrc
```

确认工具可用：

``` bash
which fetch
which gclient
which gn
which ninja
```

### 1.2 获取 WebRTC 源码

``` bash
fetch --nohooks webrtc
cd src
gclient sync
```

`fetch --nohooks webrtc` 获取 WebRTC 源码工作区；`gclient sync` 根据
DEPS 文件同步依赖。

------------------------------------------------------------------------

## 2. 更新远程分支并切换到 M115

### 2.1 更新分支信息

``` bash
gclient sync --with_branch_heads
git fetch
git branch -r
git branch -a
```

也可以直接更新当前仓库的远程分支：

``` bash
git fetch origin
git branch -r
```

### 2.2 查询 Chromium 版本与分支的对应关系

官方查询页面：

-   [Chromium Dash -
    Branches](https://chromiumdash.appspot.com/branches)

根据目标 M115 发布版本，查询对应的 branch-heads 分支号。

### 2.3 切换到指定分支

原始记录使用 `5359` 作为示例：

``` bash
git checkout -b m_local refs/remotes/branch-heads/5359
gclient sync --with_branch_heads --with_tags
```

> 注意：`5359` 需要以 Chromium Dash
> 查询结果为准，不要仅凭示例值判断它就是所需的 M115
> 补丁版本。若本地已存在 `m_local`
> 分支，可先检查分支状态，再决定是否切换或更新。

------------------------------------------------------------------------

## 3. 安装 Linux sysroot

WebRTC 的 Linux 交叉编译通常需要对应目标架构的 sysroot。

### 3.1 ARM 32 位

``` bash
./build/linux/sysroot_scripts/install-sysroot.py --arch=arm
```

### 3.2 ARM64 / AArch64

``` bash
./build/linux/sysroot_scripts/install-sysroot.py --arch=arm64
```

ARM64 编译前执行：

``` bash
cd src
./build/linux/sysroot_scripts/install-sysroot.py --arch=arm64
```

------------------------------------------------------------------------

## 4. x86_64 编译

### 4.1 生成 Ninja 构建文件

``` bash
gn gen out/Debug_x64 --args='
is_debug=true
rtc_include_tests=false
treat_warnings_as_errors=false
use_rtti=true
is_component_build=false
enable_iterator_debugging=false
rtc_enable_libevent=false
rtc_use_h264=true
rtc_build_libevent=false
is_clang=false
use_sysroot=false
use_custom_libcxx=false
use_custom_libcxx_for_host=false
target_os="linux"
target_cpu="x64"
'
```

### 4.2 编译

``` bash
ninja -C out/Debug_x64 -j 8
```

### 4.3 查看清理命令（预览）

``` bash
ninja -C out/Debug_x64 -n -t clean
```

`-n` 表示只显示将要执行的命令，不实际执行清理。确认需要清理后，再执行：

``` bash
ninja -C out/Debug_x64 -t clean
```

------------------------------------------------------------------------

## 5. ARM64 编译

### 5.1 安装 ARM64 sysroot

``` bash
./build/linux/sysroot_scripts/install-sysroot.py --arch=arm64
```

### 5.2 原始 Debug 配置

原始记录中的第一组 ARM64 配置如下：

``` bash
gn gen out/Debug_arm64 --args='
is_debug=true
rtc_include_tests=false
treat_warnings_as_errors=false
use_rtti=true
is_component_build=false
enable_iterator_debugging=false
rtc_use_h264=true
rtc_build_libevent=false
is_clang=false
use_sysroot=true
use_custom_libcxx=false
use_custom_libcxx_for_host=false
target_os="linux"
target_cpu="arm64"
'
```

### 5.3 原始 Release 配置

原始记录中的第二组 ARM64 配置如下：

``` bash
gn gen out/Debug_arm64 --args='
rtc_use_x11=false
rtc_use_pipewire=false
is_clang=true
use_sysroot=true
target_cpu="arm64"
is_chrome_branded=true
is_debug=false
use_custom_libcxx=false
rtc_include_tests=false
rtc_enable_protobuf=false
rtc_build_examples=false
rtc_build_tools=false
treat_warnings_as_errors=false
rtc_enable_libevent=false
rtc_build_libevent=false
'
```

> 第二组配置虽然输出目录名为 `Debug_arm64`，但设置了
> `is_debug=false`，实际是 Release 构建配置。建议改用
> `out/Release_arm64`，避免目录名称造成误解。

### 5.4 编译

``` bash
ninja -C out/Debug_arm64 -j 8 -v
```

### 5.5 查看清理命令（预览）

``` bash
ninja -C out/Debug_arm64 -n -t clean
```

确认需要清理后执行：

``` bash
ninja -C out/Debug_arm64 -t clean
```

------------------------------------------------------------------------

## 6. 编译生成 ARM64 的 libwebrtc.a

### 6.1 生成构建文件

原始记录中的 GN 参数：

``` bash
gn gen out/Debug_arm64 --args='
rtc_use_x11=false
rtc_use_pipewire=false
is_clang=true
use_sysroot=true
target_cpu="arm64"
is_chrome_branded=true
is_debug=false
use_custom_libcxx=false
rtc_include_tests=false
rtc_enable_protobuf=false
rtc_build_examples=false
rtc_build_tools=false
treat_warnings_as_errors=false
rtc_enable_libevent=false
rtc_build_libevent=false
'
```

记录中的 GN 输出：

``` text
Done. Made 1192 targets from 272 files in 587ms
```

### 6.2 编译指定目标

``` bash
ninja -C out/Debug_arm64 \
  webrtc \
  rtc_json \
  jsoncpp \
  builtin_video_decoder_factory \
  builtin_video_encoder_factory \
  peerconnection \
  p2p_server_utils \
  task_queue \
  default_task_queue_factory
```

### 6.3 编译结果

原始编译记录：

``` text
ninja: Entering directory `out/Release'
[51/3369] CXX obj/api/audio_codecs/audio_codecs_api/audio_codec_pair_id.o
[3369/3369] AR obj/libwebrtc.a
```

静态库目标文件：

``` text
out/Release/obj/libwebrtc.a
```

实际输出路径以本次 `gn gen` 使用的构建目录为准。例如使用
`out/Debug_arm64` 时，应检查：

``` bash
ls -lh out/Debug_arm64/obj/libwebrtc.a
```

------------------------------------------------------------------------

## 7. M115 定制化编译配置（原始记录）

原始记录中的 M115 GN
命令如下。此配置保留为参考，**其中存在疑似拼写/语法错误，必须先按下一节检查后再执行**。

``` bash
gn gen out/Debug_arm64 --args='
is_debug=false
target_os="linux"
target_cpu="arm64"
use_gio=false
use_glib=false
rtc_build_examples=false
rtc_include_tests=false
rtc_use_pipewire=false
rtc_use_x11=false
rtc_use_dummy_audio_file_devices=true
rtc_include_pulse_audio=false
rtc_build_tools=false
rtc_build_embedded=true
use_custom_libcxx=false
treat_warnings_as_errors=false
is_clang=false
rtc_build_ssl=false
rtc_enable_libevent=false
rtc_ssl_root="/mnt/dev_data/webrtc_code_copy/openssl/install/root/usr"
use_rtti=true
rtc_libvpx_build_vp9=false
rtc_enable_grpc=false
rtc_enable_protobuf=false
'
```

编译：

``` bash
ninja -C ./out/Debug_arm64 -j 8 -v
```

------------------------------------------------------------------------

## 8. GN 配置检查与注意事项

原始命令中有一些参数写法值得重点检查：

  --------------------------------------------------------------------------------------
  原始写法                            问题 / 建议
  ----------------------------------- --------------------------------------------------
  `target_os= "linux"`                建议写成 `target_os="linux"`

  `rtc_build_examples-false`          应检查并改为赋值形式 `rtc_build_examples=false`

  `treat_warnings_as_errors-false`    应检查并改为 `treat_warnings_as_errors=false`

  `rt_include_pulse_audio=false`      疑似漏写 `rtc_` 前缀；需用 `gn args` /
                                      `gn args --list` 核实 M115 中的实际参数名

  `rtc_build_ssl-false`               应检查并改为 `rtc_build_ssl=false`

  `rtc_enable_grpc = false`           GN 中通常使用 `rtc_enable_grpc=false`

  `rtc_enable_protobuf = false`       GN 中通常使用 `rtc_enable_protobuf=false`

  `is_clang=false`                    与 Chromium/WebRTC 常见 Linux
                                      构建工具链配置不同；交叉编译时应确认是否具备对应
                                      GCC 工具链和完整 sysroot

  `rtc_ssl_root=...`                  需确认 M115 源码中确实定义并使用该 GN 参数

  `rtc_build_embedded=true`           需确认该参数在当前 M115 源码分支中存在
  --------------------------------------------------------------------------------------

### 8.1 检查参数是否存在

在源码根目录执行：

``` bash
gn args out/Debug_arm64 --list
```

检查某个参数：

``` bash
gn args out/Debug_arm64 --list | grep -E \
'rtc_build_ssl|rtc_ssl_root|rtc_build_embedded|rtc_include_pulse_audio|rtc_enable_grpc|rtc_enable_protobuf'
```

如果参数不在当前版本的 GN 参数列表中，不要直接假设它有效。

### 8.2 检查最终生效的 GN 参数

``` bash
gn args out/Debug_arm64
```

也可以查看生成目录中的参数文件：

``` bash
cat out/Debug_arm64/args.gn
```

### 8.3 检查目标架构和工具链

``` bash
gn desc out/Debug_arm64 //:webrtc
```

必要时检查 Ninja 命令中的编译器、目标三元组和 sysroot：

``` bash
ninja -C out/Debug_arm64 -t commands | head -n 30
```

------------------------------------------------------------------------

## 9. 常用命令速查

``` bash
# 更新远程分支
git fetch origin
git branch -r

# 同步 WebRTC 依赖
gclient sync

# 同步远程分支和 tags
gclient sync --with_branch_heads --with_tags

# 安装 ARM64 sysroot
./build/linux/sysroot_scripts/install-sysroot.py --arch=arm64

# 生成 ARM64 构建目录
gn gen out/Debug_arm64 --args='target_os="linux" target_cpu="arm64" is_debug=false'

# 编译
ninja -C out/Debug_arm64 -j 8 -v

# 查看清理操作（不执行）
ninja -C out/Debug_arm64 -n -t clean

# 清理
ninja -C out/Debug_arm64 -t clean

# 检查静态库
ls -lh out/Debug_arm64/obj/libwebrtc.a
```

------------------------------------------------------------------------

## 10. 参考资料

1.  Chromium
    分支与发布版本对应关系：<https://chromiumdash.appspot.com/branches>
2.  depot_tools
    源码：<https://chromium.googlesource.com/chromium/tools/depot_tools.git>
3.  WebRTC
    媒体协商：CreatePeerConnectionFactory、CreatePeerConnection、CreateOffer\
    <https://chensongpoixs.github.io/2022/01/09/WebRTC%E5%AA%92%E4%BD%93%E5%8D%8F%E5%95%86%E4%B9%8BCreatePeerConnectionFactory-CreatePeerConnection-CreateOffer/>

------------------------------------------------------------------------

## 11. 编译完成后的检查

``` bash
# 确认静态库存在
test -f out/Debug_arm64/obj/libwebrtc.a && echo "libwebrtc.a exists"

# 查看文件格式和架构
file out/Debug_arm64/obj/libwebrtc.a

# 查看静态库成员
ar -t out/Debug_arm64/obj/libwebrtc.a | head
```

对于 ARM64 交叉编译，建议再抽查静态库成员目标文件的 ELF 架构，确认它们是
AArch64，而不是宿主机 x86_64。

