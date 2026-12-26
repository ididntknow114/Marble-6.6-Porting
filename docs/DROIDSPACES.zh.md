# Droidspaces 容器支持

Marble 6.6.165 的 Rootless 和 Nova 两个构建都带有 Droidspaces 所需的命名空间、IPC、devtmpfs 和网络特性。Droidspaces 项目见 [ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS)。

## 合入内容

- `patches/kernel/droidspaces-sysvipc-kabi.patch`：取自 Droidspaces 官方 GKI below-6.12 的 6/7/8 槽位版本，并把 `task_struct` 的 `sysvsem`、`sysvshm` 放进 `ANDROID_KABI` 保留区，开启 `CONFIG_SYSVIPC` 时结构大小和符号 CRC 不变。Marble 的 `sched.h` 在保留区后有 `CONFIG_RV` 条件块，官方补丁上下文不匹配，因此按本树重新生成了补丁，改动内容相同。
- `config/kernels/droidspaces.fragment`：在两个变体的 `merge_config.sh` 阶段最后合入。
- `ci/marble-sources.sh`：在 stable 合并树校验之后应用上述补丁，并把 fragment 加入合并列表。
- `ci/marble-build.py`：构建前断言相关选项已经开启，并拒绝构建意外打开的 `CONFIG_CFS_BANDWIDTH`、`CONFIG_CGROUP_PIDS`。

## 开启的选项

必需项：`CONFIG_SYSVIPC`、`CONFIG_POSIX_MQUEUE`、`CONFIG_IPC_NS`、`CONFIG_PID_NS`、`CONFIG_DEVTMPFS`、`CONFIG_SECCOMP_FILTER`。

推荐与可选项：`CONFIG_USER_NS`、`CONFIG_TMPFS_POSIX_ACL`、`CONFIG_TMPFS_XATTR`、`CONFIG_NETFILTER_XT_MATCH_ADDRTYPE`、`CONFIG_IP6_NF_NAT`、`CONFIG_IP6_NF_TARGET_MASQUERADE`、`CONFIG_MACVLAN`，以及 UFW / Fail2Ban 使用的 `NETFILTER_XT_TARGET_LOG`、`NETFILTER_XT_MATCH_RECENT`、`IP_SET`、`IP_SET_HASH_IP`、`IP_SET_HASH_NET`、`NETFILTER_XT_SET`。

`CONFIG_CFS_BANDWIDTH` 和 `CONFIG_CGROUP_PIDS` 保持关闭。它们会改变调度器和 cgroup 结构体，导致冻结的 Marble KMI 校验失败，因此容器里的 `--cpus` 和 `--pids-limit` 不可用。要启用它们必须先重建全部模块并重新生成 KMI 基线，不能只改配置。

## 构建后检查

```sh
grep -E '^(# )?CONFIG_(SYSVIPC|POSIX_MQUEUE|IPC_NS|DEVTMPFS|USER_NS|MACVLAN|IP6_NF_NAT)=' out/.config
grep -E '^CONFIG_(CFS_BANDWIDTH|CGROUP_PIDS)=' out/.config || echo "kABI-sensitive limits off"
```

`kernel (rootless)` 和 `kernel (nova)` 都应出现上述必需项。KMI 检查仍按 [KMI.zh.md](KMI.zh.md) 执行，不能把不同构建的模块混用。

## 实机验收

1. 使用同一次构建的 `Image`、`modules.tar.zst`、`early.tar.zst`。
2. 设备有 root：Nova 版自带 KernelSU；Rootless 版依赖 ROM 提供的 root 方案。
3. 打开 Droidspaces → 设置 → 要求（Requirements）→ 检查要求（Check Requirements）。`[MUST HAVE]` 应全部通过。
4. 再启动一个最小容器，例如 Alpine，确认 PID/IPC 隔离、devtmpfs 和网络模式符合预期。

构建只验证配置与静态 KMI；真实容器启动、网络和硬件共享仍需在设备上测试。
