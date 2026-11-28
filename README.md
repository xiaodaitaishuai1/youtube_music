# YouTube Music Data

供 Android 应用使用的 Kotlin 音乐数据组件。宿主应用可以用匿名会话浏览 YouTube Music 的公开目录、搜索歌曲、读取歌词，并为选中的歌曲解析短期播放地址。界面和播放控制由宿主应用提供。

## 可以获取哪些数据

| 场景 | 对应接口 |
| --- | --- |
| 做发现页或分类页 | `home`、`moodAndGenres` |
| 搜索时显示建议和结果 | `searchSuggestions`、`search` |
| 打开艺人、专辑或歌单详情 | `artist`、`album`、`playlist` |
| 为播放页读取歌词和音频地址 | `resolveLyrics`、`resolveStream` |

## 接入已有应用

1. 宿主模块最低支持 Android 8.0（API 26）。将 [meloora-music-data.aar](meloora-music-data.aar) 放进模块的 `libs/` 目录。
2. 在 Manifest 声明 `android.permission.INTERNET`，并在 Gradle 中添加本地 AAR 和运行时依赖。可直接复制 [AAR 接入指南](AAR_USAGE.md) 中适合项目的 Kotlin DSL 或 Groovy 配置。
3. 在协程中调用 `YoutubeMusicDataClient.createAnonymousSession()` 建立会话，再用会话调用 `home` 或 `search`。宿主应保存成功响应中的 `updatedSession`，供后续请求使用。

接入指南还提供播放地址有效期、请求头和错误处理的示例。完整接口见 [YoutubeMusicDataClient.kt](youtube-music-data/src/main/kotlin/com/music/player/yt/data/YoutubeMusicDataClient.kt)。

## 运行示例与构建 AAR

用 JDK 17 和 Android SDK Platform 36 打开项目，选择 [sample](sample/) 模块运行示例。示例依赖实际的 Release AAR，可用于对照宿主接入方式。

在仓库根目录运行以下命令，可同时生成标准文件 `youtube-music-data-release.aar` 和供 Meloora 使用的同内容文件 `meloora-music-data.aar`。

```powershell
.\gradlew.bat buildReleaseArtifacts
```
