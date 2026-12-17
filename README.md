# QRB ROS Audio 文档

用于协作评审和版本管理的音频需求与实现说明。

## 从这里开始

**[当前需求与实现对照](current_requirements_and_implementation.md)**：需求范围、架构、完成情况、接口差异、历史验证摘要和后续验收工作。当前整理基线为 2026-12-17，后续通过 PR 更新。

当前交付方向改为 Ubuntu 24.04 系统 WebRTC 0.3.1，默认 NS/VAD；AEC 需求保留但不计入本轮默认交付。本轮代码已推送至服务仓库，提交为 [`fbdd08b`](https://github.com/dustyheart/qrb_ros_audio_service/commit/fbdd08bff079d8d46ffdec336778ec060650b440)；Linux/ROS 构建与板端验证待完成。

首批只发布当前对照文档及协作文件。作为编写依据的历史需求、设计和详细测试报告保留在原工作区，尚未发布到此仓库。

## 参与评审和修改

1. 对需求或实现有疑问时，创建 Issue 并注明文档章节。
2. 修改文档时，从 `main` 创建分支，提交 Pull Request。
3. PR 中说明修改原因、影响范围和证据；需要同事确认的内容标为“待确认”。
4. 经同事 review 后合并，保留 Git 历史以便追溯。

可以 fork 仓库后修改并提交 PR；有写权限的同事也可直接在仓库新建分支。更多约定见 [协作说明](CONTRIBUTING.md)。这是协作约定，未配置强制分支保护或指定审核人。

## 关联代码

- [音频服务仓库](https://github.com/dustyheart/qrb_ros_audio_service)
- [ROS 接口仓库](https://github.com/dustyheart/qrb_ros_interfaces)

本仓库维护文档，不替代代码仓库的构建与测试结果。
