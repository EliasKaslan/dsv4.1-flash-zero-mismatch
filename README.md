# DeepSeek V4.1 Flash 训推一致性

当前定版为 [1209（DQ，v13）](性能分析优化/DeepSeek%20V4.1%20Flash%20Rollout%20性能优化记录.md#v13)。同机四卡 Top32 固定负载下，整步较 1203 原生缩短 16.61%，Rollout 仍多用 20.91%。四步共 786,432 个有效输出 token 的训推 FP32 logprob 逐位一致。
