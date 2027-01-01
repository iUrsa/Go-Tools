# Go-Tools
中文 ｜ [English](./README_EN.md)

一个持续更新的日常实用工具仓库，涵盖音频频谱视频、图片拼接、长图滚动视频、视频格式转换等场景。文件在本机处理，无需后端服务。

## 工具列表

- **[NormSpect Studio](https://github.com/iUrsa/Go-Tools/tree/main/NormSpect%20Studio)**：音频频谱视频生成器，导入音频即可生成动态频谱动画并导出带音频的视频。
- **[ImagesToImage](https://github.com/iUrsa/Go-Tools/tree/main/ImagesToImage)**：多图片拼接长图工具，支持纵向/横向拼接、排序和参数调整。
- **[LongImageToVideo](https://github.com/iUrsa/Go-Tools/tree/main/LongImageToVideo)**：长图滚动视频生成器，可将长图转换为滚动播放的 MP4 视频。
- **[Video format conversion (Webm to mp4)](https://github.com/iUrsa/Go-Tools/tree/main/Video%20format%20conversion%20(Webm%20to%20mp4))**：Windows 批处理脚本，配合 FFmpeg 将 WebM 批量转换为 MP4。

## 快速使用

多数工具只需在浏览器中打开对应目录下的 `index.html` 即可使用。

 - **LongImageToVideo**：需通过本地 HTTP 服务访问：

    ```bash
    cd LongImageToVideo
    python3 -m http.server 8080
    # 浏览器打开 http://localhost:8080/
    ```

- **Video format conversion (Webm to mp4)**：需先安装 FFmpeg，再双击 `.bat` 脚本并按提示拖入 WebM 文件。

## 技术特点

- 纯前端优先，零安装、即开即用
- 文件本地处理，不上传服务器
- 无后端依赖，除 FFmpeg.wasm 首次加载外无需联网
- 桌面与移动端浏览器均可使用
- 全部代码由 AI 生成
