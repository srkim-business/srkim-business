[![vLLM contributor](https://img.shields.io/badge/vLLM-contributor-30A2FF)](https://github.com/vllm-project/vllm/pulls?q=is%3Apr+is%3Amerged+author%3Asrkim-business)
[![vLLM merged PRs](https://img.shields.io/github/issues-search?query=repo%3Avllm-project%2Fvllm%20is%3Apr%20is%3Amerged%20author%3Asrkim-business&label=vLLM%20merged%20PRs)](https://github.com/vllm-project/vllm/pulls?q=is%3Apr+is%3Amerged+author%3Asrkim-business)

I run vLLM on an on-prem GPU Kubernetes cluster. When something breaks in production, I trace it upstream and send the fix with a reproducer.

### Open source
- **vLLM** [#62318](https://github.com/vllm-project/vllm/pull/62318): fix loading Qwen3.8-Flash-Next checkpoints with quantized q/k/v and a BF16 QSA indexer (v0.34.0), issue [#62308](https://github.com/vllm-project/vllm/issues/62308)
- **vLLM** [#65059](https://github.com/vllm-project/vllm/pull/65059): stop the MoE top-k gating PDL launch attribute from slowing CUDA graph replay on pre-Hopper GPUs (v0.34.0), issue [#65055](https://github.com/vllm-project/vllm/issues/65055) (A100 CUDA graph benchmark)
