# 集合吧超级万宁叔 · 多人换角色

用 **Seedance 2.5 的参考任务模式**生成多人集结视频。包内视频提供镜头、动作和节奏，每张人物照对应一个出场角色。角色再次入镜或多人同框时沿用同一张照片。

[下载 Skill 压缩包](https://github.com/guangyuniu8023-arch/hero-assembly-remix/releases/latest/download/hero-assembly-remix.zip) · [查看角色对照图](references/cast.jpg) · [查看完整提示词](SKILL.md#发给模型的提示词) · [下载 1080p 参考视频](https://raw.githubusercontent.com/guangyuniu8023-arch/hero-assembly-remix/d5a8ef67c47bf83e4cc74c6a68c29d5fe33311c2/assets/reference-1080p.mp4)

## 使用方法

1. 将压缩包导入支持 Skill 的工具，或解压后把整个 `hero-assembly-remix` 文件夹放入技能目录。运行环境需要能调用 Seedance 2.5 参考任务，并能同时传入参考视频和人物照片。
2. 选择 `$hero-assembly-remix`，一次发送多张清晰的单人照。默认按上传顺序依次分配给 01、02、03 等角色，其余角色沿用参考视频中的人物。
3. 想跳过前面的角色时，发送照片并注明编号。下面的示例会让第一位朋友穿红色长衣，第二位朋友出演结尾前景的黑短袖角色。

> 图 1 换 08，图 2 换 09，其他人保持原样。

只想看角色时，发送“查看角色对照图”即可，不会发起生成。请只在生成工具中提交已获授权的人物照，无需把照片上传到本仓库。

## 参考任务

提示词以“这是一个参考任务。”开头。视频为 1920 × 1080、16:9、约 19.25 秒。技能按角色出场时间、造型和再次入镜位置填写对应关系。生成结果取决于模型和运行环境，建议重点检查遮挡后重现的角色和最后两秒的多人同框。

<img src="references/cast.jpg" width="720" alt="10 个角色的编号、出场造型与结尾同框位置">

## 素材与许可

参考视频来自[阿俊剪视频《集合吧超级万宁叔》](https://www.douyin.com/video/7719686245769925839)，角色对照图使用了该视频的画面。[MIT 许可](LICENSE)仅适用于技能指令和配置，视频、音频及截图的权利归各自权利人所有。
