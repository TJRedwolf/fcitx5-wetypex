# X11 快捷键语音

全局快捷键语音适用于原生 X11。按一次开始，再按一次结束。悬浮条显示进度，最终结果通过已有的语音剪贴板通道复制，可以在需要的窗口手动粘贴。复制由设置里的「识别后复制到剪贴板」控制。

## 构建和绑定

源码构建时启用 `-DWETYPE_X11_VOICE_PAD=ON`。构建需要 Cairo、Fontconfig、X11、Xrender、Xext 和 Xinerama 的开发包。安装后，在桌面的全局快捷键设置里绑定以下命令。例如，可以绑定 `Ctrl+F11`。

```sh
wetypex-voice-pad trigger
```

录音使用设置中选定的识别方式。输入法内的按住说话、上屏和取消流程见[流式语音输入](voice-input.md)。

悬浮条需要桌面会话的 `DISPLAY` 和 `XDG_RUNTIME_DIR`。在独占全屏程序里，悬浮条的显示取决于窗口管理器。
