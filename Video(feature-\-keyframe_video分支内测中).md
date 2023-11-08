# Video功能说明
本Wiki用于指导用户在使用EasyPhoto的特定分支，完成基于人像Lora训练后，如何使用EasyPhoto完成以下的几种功能

* Text2Video  ：使用指定user_id + 描述文本，进行具有指定人脸的视频生成
* Image2Video ：使用指定user_id + 模板图片 + 描述， 进行人脸图片的动态视频生成。
* Video2Video ：使用指定user_id 完成视频换脸

PS:如果你不熟悉分支安装，可以跳到文末的 #分支安装说明，查询具体安装方案，使用该功能默认用户已经完成了EasyPhoto人脸模型的训练。

## 启动项 **必须打开 --xformers 启动项，否则24G显存都会爆**


## UI 简介
下图是Text2Video的翻译简介。
![video_ui](https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/11889926/2d9afabd-c01c-49f9-a074-2ff1751eea56)

# 功能说明
## Text2Video
### 原理与功能
原理：我们通过集成AnimateDiff [repo](https://github.com/continue-revolution/sd-webui-animatediff)算法的跨帧Attention技术到EasyPhoto插件，实现整个视频片段上顺滑的人脸生成。
1. 在Text2Video功能中,我们首先使用(AnimateDiff设置的SD模型 + mm_sd_v15_v2.ckpt(Animate运动先验模型))，以及用户设定的prompt 和 AnimateDiff相关参数，生成一段顺滑的带有人脸的视频。
2. 在生成的视频上逐帧进行EasyPhoto的前处理，然后对视频按照AnimateDiff的设置，使用 (EP选择的SD模型 + AnimateDiff priormodel + UserLora) 进行视频片段上的人脸重绘，用于和指定ID足够相似的顺滑的人脸。
3. 在重绘后的结果上，逐帧进行EasyPhoto的后处理，提升人脸的美观度和全局的和谐程度

### 文到视频UI介绍
![t2i_UI](http://pai-vision-data-hz.oss-accelerate.aliyuncs.com/easyphoto/data/video/text2video/t2i_ui.png)

### 结果展示

| GIF | video prompt |
| --- | --- |
| <img src="http://pai-vision-data-hz.oss-accelerate.aliyuncs.com/easyphoto/data/video/text2video/40s3.gif" width="400"> | A realistic upper-body portrait of a girl sitting at a street corner during a festive evening. She is wearing a casual T-shirt and her expression is one of happiness as she smiles at the viewer, conveying a sense of holiday cheer. The scene is illuminated by the soft glow of street lights and festive decorations, adding a warm and inviting ambiance. The focus is on the girl with a shallow depth of field, highlighting her features and the joyful twinkle in her eyes, while the background buzz of the city adds a dynamic yet cozy backdrop. |
| <img src="http://pai-vision-data-hz.oss-accelerate.aliyuncs.com/easyphoto/data/video/text2video/00004.gif" width="400">| A realistic portrait of a girl on a rainy night, captured mid-stride as she walks along a glistening urban street. She's wearing a waterproof jacket and rain boots, embodying a modern, casual style. The girl glances over her shoulder, offering a gentle, enigmatic smile to the viewer. The scene is steeped in the ambiance of a 'rainy night melody,' with the raindrops creating a rhythmic pattern on the ground and the city lights softly blurred in the background. The depth of field is shallow, focusing on the girl's features, as the rain adds a layer of texture and the street lights cast a dramatic yet warm glow, enhancing the cinematic quality of the moment. |
| <img src="https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/11889926/60911a8f-d8a7-449a-8f72-d488c92f8c63" width="400"> | A realistic portrait of a girl on a rainy night, captured mid-stride as she walks along a glistening urban street. |
| https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/11889926/d49b8479-0770-4ab7-87f1-cfdf84551f63 | A realistic portrait of a girl smile, beside the lake. |


https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/11889926/4e00e1e8-ac03-4576-be42-f746c9dcbc9c








## Image2Video
### 原理与功能
#### 单图模式
* 与Text2Video类似，不同的是用户会输入一张图作为封面图，然后将Text2Video.1使用文本生成视频，改为使用输入图片作为初始的init_latent并指定一定系数的随机衰减构成[init_latent,...]构成初始化的潜变量，结合文本prompt监督，生成Text2Video.1的视频。


#### 首尾图模式
* 与单图模式类似，但需要传首尾图，修改了潜变量的初始化，从单图的init_latent 变成首图和尾图的插值 构成的 [init_latent, ... ,end_latent]作为初始化。从而能生成连贯的从初始图到输出图的变化视频，

| first | end | GIF | prompt |
| --- | --- | --- | --- |
| <img src="http://pai-vision-data-hz.oss-accelerate.aliyuncs.com/easyphoto/data/video/img2video_2imgs/1.jpg" width="400"> | <img src="http://pai-vision-data-hz.oss-accelerate.aliyuncs.com/easyphoto/data/video/img2video_2imgs/18.jpg" width="400"> | <img src="https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/11889926/0a29d8c2-8ba0-47b8-8a62-c8332fab12e7" width="400"> | 1girl，elegent，smiles，Gentle Autumn Sunshine |
| <img src="http://pai-vision-data-hz.oss-accelerate.aliyuncs.com/easyphoto/data/video/img2video_2imgs/1.jpg" width="400"> | <img src="http://pai-vision-data-hz.oss-accelerate.aliyuncs.com/easyphoto/data/video/img2video_2imgs/maonv.png" width="400"> | <img src="https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/11889926/beb3f4f7-fce1-4505-931a-e85dcf51a287" width="400"> | 1girl，elegent，smiles，shininglight |
| <img src="http://pai-vision-data-hz.oss-accelerate.aliyuncs.com/easyphoto/data/video/img2video_2imgs/mengnalisha_head.png" width="400"> | <img src="http://pai-vision-data-hz.oss-accelerate.aliyuncs.com/easyphoto/data/video/img2video_2imgs/maonv.png" width="400"> | ![29s3](https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/11889926/5bd323aa-a2e4-4a53-b9e3-b5d6c2730543) | 1girl，elegent，smiles，from elegent to spotlight, dark to shining|



## Video2Video
### 原理与功能
* 原理与Text2Video相同，去掉了使用AnimateDiff生成视频的步骤1，直接进行步骤2/3， 有一些原视频太大，我们不得不做一些压缩，用户可以下载原链接自行比较，网页做示意用。

| output | src | link |
| --- | --- | --- | 
|   <img src="http://pai-vision-data-hz.oss-accelerate.aliyuncs.com/easyphoto/data/video/v2videos/33s.gif" width="400"> | <img src="http://pai-vision-data-hz.oss-accelerate.aliyuncs.com/easyphoto/data/video/v2videos/luomajiari_2530_3s.gif" width="400"> | [原视频链接](http://pai-vision-data-hz.oss-accelerate.aliyuncs.com/easyphoto/data/video/v2videos/luomajiari_2530.gif)|
|  <img src="http://pai-vision-data-hz.oss-accelerate.aliyuncs.com/easyphoto/data/video/v2videos/36s3.gif" width="400"> | <img src="http://pai-vision-data-hz.oss-accelerate.aliyuncs.com/easyphoto/data/video/v2videos/ring_3644_s2.gif" width="400"> |  [原视频链接](http://pai-vision-data-hz.oss-accelerate.aliyuncs.com/easyphoto/data/video/v2videos/ring_3644.gif)|


# 分支安装
## 已安装EasyPhoto
如您已经下载并体验了EasyPhoto插件的人脸版本（main），您可进入EasyPhoto 安装目录进行分支的切换来使用（或者备份原来文件夹，然后走未安装的方案重装）：
进入EasyPhoto插件所在目录
```bash
git branch -a
git fetch origin
git checkout -b feature/keyframe_video remotes/origin/feature/keyframe_video
```

## 未安装EasyPhoto
- 【方式1】从WebUI 的网址下载安装。
![video](https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/11889926/64d3ff82-12bb-4a78-bce6-ce1da533e6e7)
- 【方式2】手动下载 EasyPhoto feature/keyframe_video 代码文件包，并放置到相关文件夹。
![download](https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/11889926/a6f5b82a-61f3-4ca6-9fd5-57eab76bc81b)
