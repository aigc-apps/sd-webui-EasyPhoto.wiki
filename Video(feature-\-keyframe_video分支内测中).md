# Video功能说明
本Wiki用于指导用户在使用EasyPhoto的特定分支，完成基于人像Lora训练后，如何使用EasyPhoto完成以下的几种功能

* Text2Video  ：使用指定user_id + 描述文本，进行具有指定人脸的视频生成
* Image2Video ：使用指定user_id + 模板图片 + 描述， 进行人脸图片的动态视频生成。
* Video2Video ：使用指定user_id 完成视频换脸


PS:如果你不熟悉分支安装，可以跳到[#分支安装说明](# 分支安装说明)，查询具体安装方案，使用该功能默认用户已经完成了EasyPhoto人脸模型的训练。

## UI 简介
下图是Text2Video的翻译简介。
![video_ui](https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/11889926/2d9afabd-c01c-49f9-a074-2ff1751eea56)

# 功能说明
## Text2Video
### 原理和功能

### 结果展示
https://github.com/aigc-apps/sd-webui-EasyPhoto/assets/11889926/bbb7e5a5-26bf-49dd-87f4-e4d21842e264

## Image2Video
## Video2Video

# 分支安装说明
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
