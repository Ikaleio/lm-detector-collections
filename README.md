# LM Detector collection archives

Raw reference collection evidence for [lm-detector](https://github.com/Ikaleio/lm-detector). Each archive contains the original sampling requests, responses, attempts, and receipts available for that batch.

这里保存 LM Detector 的原始参考采样证据。每个附件对应一个批次，保留原目录结构及该批次所含的请求、回包、采样尝试和入库收据。

The initial release contains 58 batches from the [source snapshot](https://github.com/Ikaleio/lm-detector/tree/e2d7592151c2d0002c5c942dba35400dcd950701/data/collections).
The [machine-readable index](index.json) lists the download URL, SHA-256, compressed size, and source file count for every batch.

### Restore a batch

Download the batch below, compare `shasum -a 256 <archive>` with its hash in the index, and run `tar --zstd -xf <archive>` from the root of a checkout of lm-detector. The archive restores the original `data/collections/<batch>/` path.

## Batches

| Batch | Files | Archive size |
| --- | ---: | ---: |
| [claude-fable-5.2-openrouter-anthropic-low-20261110](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/claude-fable-5.2-openrouter-anthropic-low-20261110.tar.zst) | 148 | 97.6 KiB |
| [claude-haiku-5.5-openrouter-anthropic-low-20261008](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/claude-haiku-5.5-openrouter-anthropic-low-20261008.tar.zst) | 160 | 157.4 KiB |
| [claude-opus-4.7-openrouter-anthropic-20261118](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/claude-opus-4.7-openrouter-anthropic-20261118.tar.zst) | 151 | 67.5 KiB |
| [claude-opus-4.8-openrouter-anthropic-20261118](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/claude-opus-4.8-openrouter-anthropic-20261118.tar.zst) | 147 | 68.8 KiB |
| [claude-opus-5-5-low-20260923](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/claude-opus-5-5-low-20260923.tar.zst) | 188 | 94.3 KiB |
| [claude-opus-5-openrouter-anthropic-label-preview-20261130](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/claude-opus-5-openrouter-anthropic-label-preview-20261130.tar.zst) | 1,912 | 352.9 KiB |
| [claude-sonnet-5-openrouter-anthropic-20261130](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/claude-sonnet-5-openrouter-anthropic-20261130.tar.zst) | 148 | 163.0 KiB |
| [claude-sonnet-5.5-openrouter-anthropic-20260929](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/claude-sonnet-5.5-openrouter-anthropic-20260929.tar.zst) | 148 | 173.7 KiB |
| [deepseek-v3.2-novita-20260926](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/deepseek-v3.2-novita-20260926.tar.zst) | 428 | 518.0 KiB |
| [deepseek-v4-flash-0731-novita-20260926](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/deepseek-v4-flash-0731-novita-20260926.tar.zst) | 460 | 2475.0 KiB |
| [deepseek-v4-flash-0731-siliconflow-20260926](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/deepseek-v4-flash-0731-siliconflow-20260926.tar.zst) | 91 | 68.5 KiB |
| [deepseek-v4-flash-novita-20260926](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/deepseek-v4-flash-novita-20260926.tar.zst) | 216 | 787.6 KiB |
| [deepseek-v4-pro-0813-official-20260926](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/deepseek-v4-pro-0813-official-20260926.tar.zst) | 300 | 1441.2 KiB |
| [deepseek-v4-pro-novita-20260926](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/deepseek-v4-pro-novita-20260926.tar.zst) | 312 | 1540.4 KiB |
| [deepseek-v4.1-flash-1017-openrouter-deepseek-low-20261017](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/deepseek-v4.1-flash-1017-openrouter-deepseek-low-20261017.tar.zst) | 148 | 458.1 KiB |
| [deepseek-v4.1-flash-official-20260926](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/deepseek-v4.1-flash-official-20260926.tar.zst) | 168 | 680.8 KiB |
| [ergo-1.0-openrouter-amazon-bedrock-global-default-20261202](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/ergo-1.0-openrouter-amazon-bedrock-global-default-20261202.tar.zst) | 192 | 512.7 KiB |
| [gemini-3.5-flash-lite-openrouter-google-ai-studio-minimal-20261024](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gemini-3.5-flash-lite-openrouter-google-ai-studio-minimal-20261024.tar.zst) | 148 | 68.5 KiB |
| [gemini-4-argon-openrouter-google-vertex-us-low-20261111](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gemini-4-argon-openrouter-google-vertex-us-low-20261111.tar.zst) | 148 | 64.4 KiB |
| [gemini-4-carbon-openrouter-google-vertex-us-low-20261111](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gemini-4-carbon-openrouter-google-vertex-us-low-20261111.tar.zst) | 148 | 62.3 KiB |
| [gemini-4-hydrogen-openrouter-google-vertex-global-low-20261113](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gemini-4-hydrogen-openrouter-google-vertex-global-low-20261113.tar.zst) | 148 | 238.9 KiB |
| [gemini-4-neon-openrouter-google-vertex-global-low-20261119](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gemini-4-neon-openrouter-google-vertex-global-low-20261119.tar.zst) | 156 | 235.0 KiB |
| [gemini-4-route-resample-20261119](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gemini-4-route-resample-20261119.tar.zst) | 1,335 | 1666.4 KiB |
| [glm-5.3-flash-z-ai](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/glm-5.3-flash-z-ai.tar.zst) | 195 | 639.0 KiB |
| [glm-5.3-flashx-z-ai](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/glm-5.3-flashx-z-ai.tar.zst) | 148 | 380.5 KiB |
| [glm-5.4-z-ai-coding-plan-20261123](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/glm-5.4-z-ai-coding-plan-20261123.tar.zst) | 158 | 821.1 KiB |
| [gpt-5.4-openai-direct-20260930](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gpt-5.4-openai-direct-20260930.tar.zst) | 160 | 898.5 KiB |
| [gpt-5.5-openai-direct-20260930](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gpt-5.5-openai-direct-20260930.tar.zst) | 148 | 762.5 KiB |
| [gpt-5.6-luna-openai-direct-20260930](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gpt-5.6-luna-openai-direct-20260930.tar.zst) | 156 | 804.5 KiB |
| [gpt-5.6-sol-openai-direct-20260930](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gpt-5.6-sol-openai-direct-20260930.tar.zst) | 148 | 797.3 KiB |
| [gpt-5.6-terra-openai-direct-20260930](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gpt-5.6-terra-openai-direct-20260930.tar.zst) | 152 | 852.2 KiB |
| [gpt-6-astra-openai-direct-20260930](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gpt-6-astra-openai-direct-20260930.tar.zst) | 163 | 702.1 KiB |
| [gpt-6-sol-openai-direct-20260928](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gpt-6-sol-openai-direct-20260928.tar.zst) | 148 | 678.8 KiB |
| [gpt-6-sol-openai-direct-cc-20260928](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gpt-6-sol-openai-direct-cc-20260928.tar.zst) | 15 | 5.3 KiB |
| [gpt-6.1-sol-openrouter-openai-20260930](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gpt-6.1-sol-openrouter-openai-20260930.tar.zst) | 150 | 164.1 KiB |
| [gpt-6.1-terra-openrouter-openai-low-20261027](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gpt-6.1-terra-openrouter-openai-low-20261027.tar.zst) | 148 | 172.1 KiB |
| [gpt-6.2-astra-openrouter-openai-low-20261118](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gpt-6.2-astra-openrouter-openai-low-20261118.tar.zst) | 152 | 208.8 KiB |
| [gpt-6.2-sol-openrouter-openai-low-20261118](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/gpt-6.2-sol-openrouter-openai-low-20261118.tar.zst) | 152 | 210.1 KiB |
| [hy4-flash-openrouter-tencent-fp8-none-20261119](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/hy4-flash-openrouter-tencent-fp8-none-20261119.tar.zst) | 160 | 98.6 KiB |
| [hy4-openrouter-tencent-fp4-none-20261119](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/hy4-openrouter-tencent-fp4-none-20261119.tar.zst) | 168 | 118.8 KiB |
| [kimi-k3-moonshotai-20260914](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/kimi-k3-moonshotai-20260914.tar.zst) | 9 | 227.1 KiB |
| [kimi-k3.1-pro-openrouter-moonshotai-none-20261024](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/kimi-k3.1-pro-openrouter-moonshotai-none-20261024.tar.zst) | 216 | 185.1 KiB |
| [minimax-m3.1-flash-openrouter-minimax-low-20261025](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/minimax-m3.1-flash-openrouter-minimax-low-20261025.tar.zst) | 156 | 126.5 KiB |
| [minimax-m4-openrouter-minimax-low-20261204](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/minimax-m4-openrouter-minimax-low-20261204.tar.zst) | 148 | 121.2 KiB |
| [muse-ember-openrouter-meta-low-20261110](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/muse-ember-openrouter-meta-low-20261110.tar.zst) | 148 | 388.2 KiB |
| [muse-wonder-openrouter-meta-low-20261013](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/muse-wonder-openrouter-meta-low-20261013.tar.zst) | 148 | 341.4 KiB |
| [openpangu-2.0-flash-huaweicloud-20261103](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/openpangu-2.0-flash-huaweicloud-20261103.tar.zst) | 131 | 479.9 KiB |
| [openpangu-2.0-flash-huaweicloud-none-20261103](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/openpangu-2.0-flash-huaweicloud-none-20261103.tar.zst) | 160 | 267.9 KiB |
| [openpangu-2.0-pro-huaweicloud-20261103](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/openpangu-2.0-pro-huaweicloud-20261103.tar.zst) | 119 | 351.3 KiB |
| [openpangu-2.0-pro-huaweicloud-none-20261103](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/openpangu-2.0-pro-huaweicloud-none-20261103.tar.zst) | 156 | 254.6 KiB |
| [openrouter-20260922](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/openrouter-20260922.tar.zst) | 2,675 | 4050.1 KiB |
| [openrouter-gpt6-20260923-low](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/openrouter-gpt6-20260923-low.tar.zst) | 346 | 492.6 KiB |
| [qwen4-max-openrouter-alibaba-minimal-20261129](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/qwen4-max-openrouter-alibaba-minimal-20261129.tar.zst) | 148 | 213.9 KiB |
| [seed-qwen-20261003](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/seed-qwen-20261003.tar.zst) | 1,363 | 2551.0 KiB |
| [step-5-openrouter-stepfun-fp8-low-20261201](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/step-5-openrouter-stepfun-fp8-low-20261201.tar.zst) | 152 | 150.8 KiB |
| [step-5-preview-20260922](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/step-5-preview-20260922.tar.zst) | 223 | 1817.7 KiB |
| [step-5-preview-20260922-low-recovery](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/step-5-preview-20260922-low-recovery.tar.zst) | 16 | 94.4 KiB |
| [swe-2.1-devin-cli-max-20261125](https://github.com/Ikaleio/lm-detector-collections/releases/download/archive-2026-12-05/swe-2.1-devin-cli-max-20261125.tar.zst) | 4 | 36.2 KiB |
