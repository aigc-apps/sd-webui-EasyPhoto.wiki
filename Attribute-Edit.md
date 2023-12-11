### 功能简介
EasyPhoto 提供了属性编辑控制器（Attribute Edit Sliders）能够在保 ID 的前提下，控制生成人物（脸部）的属性（表情、五官和年龄等），从而解决在 Additional Prompt 中输入文本提示词控制效果弱的问题。
该功能借鉴 [Concept Sliders](https://github.com/rohitgandikota/sliders) [1]，通过对比和解耦学习文本概念，以实现对生成人物（脸部）中对应属性的编辑，并保持其余属性不变。使用的 UI 如下：

![image](https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/30763967/f0374706-9f13-4788-a0fb-26dd1a04700a)


### 使用说明
+ EasyPhoto 内置了编辑年龄和微笑等属性的控制器，命名方式为 `{attribute}_{sd1/sdxl}_sliders`。例如，在 SD1 模型编辑微笑属性的控制器 `smiling_sd1_sliders`。
+ 为了保证属性编辑的平滑性，Concept Sliders 对应的 LoRA 需要在去噪的中后期才能添加到 SD 模型上。因此，EasyPhoto 集成了 [sd-webui-loractl](https://github.com/cheald/sd-webui-loractl) 插件（无需额外安装且兼容原插件）以实现 LoRA 的动态加载。
+ [sd-webui-loractl](https://github.com/cheald/sd-webui-loractl) 将原始的 LoRA 语法 `<lora:filename:multiplier>` 拓展为 `<lora:filename:multiplier@timesteps_ratio>` 形式。以 `smiling_sd1_sliders` 和进行 50 步去噪为例，在 Attribute Edit Sliders 下拉框将其选中，随后 Additional Prompt 中会添加上 `<lora:smiling_sd1_sliders:0@0, 0@0.2, 2@0.2, 2@1>`。上述字符串表示前 `50*0.2=10` 步去噪的过程中，`smiling_sd1_sliders` 没有添加到 SD 模型上，而中后 `50*(1-0.2)=40` 步的去噪过程中，`smiling_sd1_sliders` 才以强度（权重）为 2 被添加到 SD 模型上。LoRA 权重的变化过程如下图所示：

![image (84)](https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/30763967/de4bf0ea-5c1c-4058-8f3e-5de5b1c6bd0e)
+ 通过调整 `multiplier` 和 `timesteps_ratio` 来控制编辑的强弱。


### 结果展示
<img width="1083" alt="image" src="https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/30763967/3938b839-87b1-45f1-8b8a-abfdc16474b4">


### 参考文献
[1] Gandikota, Rohit, et al. "Concept Sliders: LoRA Adaptors for Precise Control in Diffusion Models." arXiv preprint arXiv:2311.12092 (2023).