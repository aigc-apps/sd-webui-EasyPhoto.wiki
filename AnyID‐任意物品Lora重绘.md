anyid 旨在将现有的EasyPhoto链路扩展到任意的商品、动物等Id上。并将持续优化算法效果。

### 算法概述

AnyID仍遵循EasyPhoto中的LoRA训练+ControlNet-based inpaint 链路。

#### 训练

我们通过LightGlue算法用上传的main图片对训练图片中的主体进行抠图，并排除异常（非当前ID数据），用于进行模型的训练。

请注意，所上传的main图片需尽可能的仅包含完整/正面的主体信息来更好的进行辅助抠图。

##### Main 图片示例

![main-case](https://github.com/aigc-apps/sd-webui-EasyPhoto/blob/anyid/images/main-case.png)

#### 推理

在训练完成后，您可切换至推理选项卡进行模型的推理。

上传一张需要替换的模版图片(template)，并进行所要替换的区域的标注，点击生成即可完成推理。

整个推理大体上分为三步：

- Step1: 将main 图片与模版图片进行匹配，并完成初步贴图，得到用于控制的图像。
- Step2: 对贴图后的结果进行形状编辑，更好的使用模版的形状。【暂时关闭】
- Step3: 用SD模型根据输入图像及相关control进行inpaint，完成最终的模型推理。

| 名称                        | 含义                                                         | 默认值 |
| --------------------------- | ------------------------------------------------------------ | ------ |
| Diffusion Steps             | Inpaint 推理步数                                             | 50     |
| Diffusion denoising stength | Inpaint 重构系数                                             | 0.7    |
| LoRA weight                 | LoRA 权重（越大越保留main特征）                              | 0.8    |
| IoU Threshold               | 匹配main和template的停止条件 （可达范围内越大越贴合，但搜索时间更长，可通过后台log查看优化过程） | 0.7    |
| Angle                       | 贴图角度（启用优化时，作为初值，禁用时直接用于贴图）         | 0.0    |
| Ratio                       | 贴图放缩比例（同上）                                         | 1.0    |
| Batch Size                  | 出图数目                                                     | 1      |
| Refine Input Mask           | 是否优化输入的Template mask                                  | True   |
| Optimize Angle and Ratio    | 是否优化贴图旋转角度及比例（关闭时直接使用angle，ratio）     | True   |
| Refine Boundry              | 是否优化边缘（开启后会对mask边界二次重绘）                   | True   |
| Pure Image                  | Main是否为颜色/花纹简单图像（开启后，整体色调保持与main主体一致，关闭后将由ipa先生成参考图像，用于保持原图花纹） | True   |
| Global Inpaint              | 是否进行全图重绘。（开启后，出图更协调，但出图时间长，显存开销大。依赖于输入的模版图像本身的分辨率） | False  |

您可在出图右侧查看结果，从左到右依次为：

- 直接inpaint结果
- refine boundary结果
- global inpaint结果
- first paste结果（贴图效果较差时，可考虑手动设置angle ratio并关闭优化）




