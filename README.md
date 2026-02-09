# fix_glm46v
A fix for OpenClaw to work with GLM4.5 and GLM4.6V

OpenClaw currently (as of Feb 07 2026) doesn't run with GLM4.5 and GLM4.6V. The reason for this is that OpenClaw requires a chat template that accepts the "developer" role. GLM4.5 and 4.6 follow a chat template that only accepts the "system" role. So you will need to provide vLLM with a custom chat template for it to work.

# How to Run
The instructions below assume you are running vLLM using the community Docker container from eugr: https://github.com/eugr/spark-vllm-docker

## 1. Get the vLLM docker container image ready
1. git clone https://github.com/eugr/spark-vllm-docker.git
2. Follow all instructions in github.com/eugr/spark-vllm-docker before the "Run" part


## 2. Run the vLLM container with the fix
This assumes you're launching a cluster of 2 DGX Sparks. Adapt accordingly:
1. git clone https://github.com/fidecastro/fix_glm46v.git (take note of the folder path)
2. Go to the spark-vllm-docker folder (cd /path/to/spark-vllm-docker)
3. Run the following command (NOTE: preserve the `--chat-template` path as is):
```
./launch-cluster.sh --apply-mod /path/to/fix_glm46v/ \
exec vllm serve zai-org/GLM-4.6V-FP8 \
 --port 8000 \
 --host 0.0.0.0 \
 --gpu-memory-utilization 0.75 \
 -tp 2  \
 --distributed-executor-backend ray  \
 --max-model-len 128000  \
 --load-format fastsafetensors  \
 --enable-auto-tool-choice \
 --tool-call-parser glm45  \
 --reasoning-parser glm45  \
 --trust-remote-code \
 --allowed-local-media-path / \
 --mm-encoder-tp-mode data \
 --chat-template /workspace/mods/fix_glm46v/chat_template_glm46v.jinja
```

Once up, your OpenClaw bot should now behave nicely with GLM4.5/GLM4.6.
