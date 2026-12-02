# ZeroTier One for Alpine Linux

为 Alpine 3.22 的 **x86（32 位，不是 x86_64）** 、**x86_64（64 位 Intel/AMD）** 和 **aarch64（arm64）** 构建 ZeroTier One 1.16.2（上游 `dev` 快照 [`899352e`](https://github.com/zerotier/ZeroTierOne/commit/899352e38405968516bb12a770f0ac02f6058fa8)，固定提交以便复现），不含 SSO。非上游官方发行包。

## 下载与安装

在 Alpine 上执行 `apk --print-arch` 确定架构。从[同一个 Release](https://github.com/IxsCN/alpine-zerotier-one/releases/latest) 下载 `package-<版本>-<架构>.tar.gz` 和 `SHA256SUMS` 到空目录。以 root 执行：

```sh
arch=$(apk --print-arch)
version=1.16.2
bundle="package-$version-$arch.tar.gz"
grep -F "  $bundle" SHA256SUMS | sha256sum -c - && tar -xzf "$bundle"
# 确认下载来源可信后，信任包内本次构建的 APK 公钥
install -m 644 ./*.pub /etc/apk/keys/
apk add openrc ./zerotier-one-*.apk
zerotier-one -v
```

每次构建独立签名，升级时使用新包随附的公钥；不需要 `--allow-untrusted`。Release 也直接提供 `zerotier-one-<版本>-<架构>`。仅需程序时，可用同一清单验证文件后 `install -m 755 zerotier-one-$version-$(apk --print-arch) /usr/local/sbin/zerotier-one`；裸二进制使用 Alpine 的动态库（含 `libstdc++`），不包含服务脚本。

## 使用 OpenRC

```sh
rc-update add zerotier-one default   # 开机自启
rc-service zerotier-one start
rc-service zerotier-one status
zerotier-cli info
zerotier-cli join <网络ID>           # 替换为自己的网络 ID，再在控制端授权
```

停止服务用 `rc-service zerotier-one stop`，取消自启用 `rc-update del zerotier-one default`。身份密钥和网络配置保存在 `/var/lib/zerotier-one`；备份时保护该目录，不要公开。创建虚拟网卡需要内核 TUN/TAP 支持；容器内还需允许访问 `/dev/net/tun` 并授予 `NET_ADMIN`。

## 构建与发布

[Alpine APK 工作流](https://github.com/IxsCN/alpine-zerotier-one/actions/workflows/apk.yml) 可由 push 或手动触发。配方位于 `zerotier-one/APKBUILD`，构建时校验源码和启动脚本的 SHA-512。三个架构各自在干净的 Alpine 容器中安装 APK，检查版本并测试 OpenRC 启停。仅当三项均成功且运行分支为 `main` 时，才发布带提交标识的 Release，附上裸二进制、APK 与公钥压缩包和 SHA-256 清单。
