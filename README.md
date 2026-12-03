# 项目介绍

本仓为昇腾 A5 的预填充 KV 缓存卸载提供三个补丁。LMCache-Ascend 负责把命中的缓存块放回 vLLM 分配的 NPU 页，kvcache-ops 提供底层算子，vLLM Ascend 补丁则适配 KV Pool 的存储连接和推理算子。各补丁分别应用到对应的上游源码。

- **[LMCache-Ascend 适配补丁](./a5_ndr_prefill_kvcache/lmcache-ascend/lmcache-ascend-dsv4_support_045_a5_ndr.patch)** 适用于 `dsv4_support_045` 分支的提交 `39f2b040dad4b0b8a5b8e0a0f41282b3a700e43c`。它根据各组 KV 的布局和分页映射计算目标地址，支持 GLM C8 中数据与缩放因子类型不同的布局。参数面从 SSD 直读已注册的 HBM 页；数据面按窗口读入 DDR，每个窗口回填 HBM 后再复用缓冲区。两条 SSD 路径均需配套的 LMCache v0.4.5 补丁。该补丁还提供可单独启用的主机内存分配方式：安装后，在支持 HostRegister 的设备上，启动推理前设置 `export LMCACHE_ASCEND_CPU_ALLOCATOR=mmap` 即可使用 mmap 分配并注册 DDR；未设置时沿用 ACL 分配器。
- **[kvcache-ops 算子补丁](./a5_ndr_prefill_kvcache/lmcache-ascend/kvcache-ops-a5-ndr.patch)** 将 PAC 解码器的比较掩码从 `int8_t` 改为 `uint8_t`。这项类型修正可独立使用。初始化上述 LMCache-Ascend 基线锁定的子模块后，在 `third_party/kvcache-ops` 目录对该补丁执行 `git apply --check` 和 `git apply`（均传入补丁绝对路径），再重新构建算子即可，无需配置 Mooncake。
- **[vLLM Ascend 适配补丁](./a5_ndr_prefill_kvcache/vllm-ascend/0001-feat-enable-independent-RDMA-Store-for-Ascend-KV-cache.patch)** 适用于 `v0.30.0rc1`。使用原生 AscendStore KV Pool 时，Mooncake Store 可使用独立的 RDMA 引擎，预填充与解码节点之间的 KV 传输继续使用原有 Ascend 引擎。补丁校验路由和副本配置，上报失败或不完整的读取，并修正 FP8 indexer 缓存写入和 DSA-CP 分片时的输出投影头交换。单独使用该 KV Pool 后端时，在 vLLM Ascend 源码根目录应用补丁并重新安装插件，将 `MOONCAKE_CONFIG_PATH` 指向 Store JSON 配置，将 `protocol` 设为 `rdma`，将 `ascend_transfer.mode` 设为已安装构建支持的 `parameter_direct` 或 `data_staging`，并关闭逐层传输（`use_layerwise=false`）。

