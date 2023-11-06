# Video功能说明
本Wiki用于指导用户在使用EasyPhoto的特定分支，完成基于人像Lora训练后，如何使用EasyPhoto完成以下的几种功能
* 使用指定user_id 完成视频换脸
* 使用指定user_id + 描述文本，进行具有指定人脸的视频生成
* 使用指定user_id + 模板图片 + 描述， 进行人脸图片的动态视频生成。

## 安装说明
### 已安装EasyPhoto
如您已经下载并体验了EasyPhoto插件的人脸版本（main），您可进入EasyPhoto 安装目录进行分支的切换来使用（或者备份原来文件夹，然后走未安装的方案重装）：
进入EasyPhoto插件所在目录
```bash
git branch -a
git fetch origin
git checkout -b feature/keyframe_video remotes/origin/feature/keyframe_video
```

### 未安装EasyPhoto
- 【方式1】从WebUI 的网址下载安装
![install](https://github.com/aigc-apps/sd-webui-EasyPhoto/blob/anyid/images/install.png)
- 【方式2】手动下载 EasyPhoto 代码文件包，并参考上面的步骤切换到feature/keyframe_video分支
