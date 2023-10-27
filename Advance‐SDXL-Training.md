# 1. ！！必读！！
* Linux或Window 必须按照下列启动项，**启动服务**才可以完成XL训练(默认参数需要24G显存)。 训练后如果需要推理，则需要使用正常的再次启动项重启服务。
+ SDXL LoRA 训练：在使用下方的启动项启动服务后，推荐关闭 `validation`。此外，设置 `rank=64` 以及 `network alpha=32` 可以在 24G 的显卡训练；设置 `rank=32` 以及 `network alpha=16` 可以在 20G 的显卡训练。
## 1.1 Window启动项设置
## 1.2 Linux启动项设置
* 训练启动项 **--use-cpu all --no-half**
如需训练，webui服务启动按照 python launch.py --use-cpu all --no-half
* 推理启动项 **无**
如果需要推理，训练后，**重新启动webui服务**，运行 python launch.py


# 2. 测评结果
1. 我们在内部发布了一次双盲测试，当前 commitid 为 的版本的效果测聘，sdxl 和 原1.5版本你对比结果如下。
2. 同时我们提供了相关的显存使用情况和速度。
## 2.1 效果对比
## 2.2 资源占用
* A10 rank32_alpha16, training 3.33s/iter, GPUMemory 18.4G


# 3. 示例展示
@hkz 5张对比图

# 4. 答疑联系
该功能为高级功能，对显存，环境要求较高，用户如遇到问题，请联系 wuziheng 和 hkz