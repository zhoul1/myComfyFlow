# myComfyFlow

这是一个 ComfyUI 用户配置文件和工作流的备份仓库。

## 安装与使用

为了确保工作流和配置正常运行，请将本仓库中的**所有内容**复制到你的 ComfyUI 安装目录下的以下路径：

```text
ComfyUI_windows_portable\ComfyUI\user
```

### 包含的内容：
- **workflows/**: 所有的自定义 ComfyUI 工作流（JSON 文件）。
- **comfyui.db**: 所有的节点状态、设置和数据库记录。
- **__manager/**: ComfyUI-Manager 的配置、缓存和通道列表。
- **comfy.settings.json**: ComfyUI 的用户界面设置。

### 注意事项：
- 在覆盖文件之前，建议先备份您本地原有的 `user` 文件夹。
- 本仓库包含完整的配置文件和数据库，建议直接同步整个目录以保持一致性。
