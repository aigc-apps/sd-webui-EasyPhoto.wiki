# 1. ！！必读！！
* 训练显存要求：24G VRAM 可以按照默认参数完成训练；20G VRAM 可以设置 `rank=32` 以及 `network alpha=16` 完成训练。**为了避免训练因为显存不足而中断，请耐心等待训练完成后，再进行 EasyPhoto Inference 或者 SD Web UI 上的操作（如 txt2img 等）**。
* 训练数据要求：训练图片的分辨率尽可能得高 (1024*1024 以上)，并确保人物头像在图片中的占比足够大（一半以上）。
* 其他注意事项：SDXL 训练请勿开启 `validation` 选项。
## 1.1 Window启动项设置
我们以秋叶包的绘世为例子，需要用户在启动前手动设置以下两个部分（需将新人改成专家模式）。感谢 @[dancemanUK](https://github.com/dancemanUK) 提供操作流程图！
![L1VzZXJzL3d6aC9MaWJyYXJ5L0FwcGxpY2F0aW9uIFN1cHBvcnQvaURpbmdUYWxrLzE3MjQxNzE5NF92Mi9JbWFnZUZpbGVzLzE2OTgzNzc0NjM0OTNfNkU2MkJFQUEtNzkyMy00OTNBLThCQTQtODIyNjEzM0VFMTg0LnBuZw==](https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/11889926/b5c1825f-ab10-45bf-bb81-2e1116cd7846)
![L1VzZXJzL3d6aC9MaWJyYXJ5L0FwcGxpY2F0aW9uIFN1cHBvcnQvaURpbmdUYWxrLzE3MjQxNzE5NF92Mi9JbWFnZUZpbGVzLzE2OTgzNzc2MjY4NjhfMDcxNjVDMjgtN0U3OS00ODhCLTlBM0ItNDQ4MEE5M0MyQUI4LnBuZw==](https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/11889926/97bbd158-4cd4-44ee-ac7e-66793bbf20ea)

## 1.2 Linux启动项设置
linux机器需要在启动webui服务打算训练时手动设置如下启动项即可。
* 训练启动项 **--use-cpu all --no-half**
如需训练，webui服务启动按照 python launch.py --use-cpu all --no-half
* 推理启动项 **无**
如果需要推理，训练后，**重新启动webui服务**，运行 python launch.py


# 2. 测评结果
1. 我们在内部发布了一次双盲测试，当前 commitid 为 的版本的效果测评，sdxl 和 原1.5版本对比结果如下。
2. 同时我们提供了相关的显存使用情况和速度。
## 2.1 效果对比
## 2.2 资源占用
* A10 rank32_alpha16, training 3.33s/iter, GPUMemory 18.4G


# 3. 示例展示
@hkz 5张对比图

# 4. 答疑联系
该功能为高级功能，对显存，环境要求较高，用户如遇到问题，请联系 wuziheng 和 hkz