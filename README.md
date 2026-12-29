# 星光圣诞 · 铃儿响叮当 🎄

**🌐 静态网页地址：<https://ayanamiglow00.github.io/christmas-music-box/>**

**📦 安装包下载（APK / Windows EXE）：<https://github.com/AyanamiGlow00/christmas-music-box/releases/latest>**

一个单文件的圣诞音乐盒网页：轻触旋转的粒子唱片，点亮的圣诞树随之展开，并响起《铃儿响叮当》。

## 下载安装

在 [Releases 页面](https://github.com/AyanamiGlow00/christmas-music-box/releases/latest) 下载对应平台的安装包：

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Android | `ChristmasMusicBox-1.0.0.apk` | 原生 WebView 壳，体积约 1 MB，安装时需允许“安装未知来源应用” |
| Windows | `ChristmasMusicBox-1.0.0-win64-setup.exe` | Tauri 安装包，体积约 3 MB |
| Windows | `ChristmasMusicBox-1.0.0-win64-portable.zip` | 免安装便携版，解压后双击 exe 即可 |

> 安装包未做商业签名，Windows SmartScreen 可能提示“未知发布者”，选择“仍要运行”即可；Windows 版依赖系统自带的 WebView2 运行时（Windows 10/11 一般已预装）。

## 功能特点

- **粒子圣诞树**：由 WebGL 渲染的点云构成，不支持 WebGL 时自动回退到 Canvas 2D
- **唱片展开动画**：点击唱片后，粒子从唱片形态汇聚、展开为立体的圣诞树
- **内嵌音乐**：整首《Jingle Bells》以 base64 直接内嵌在 HTML 中，无需任何外部资源或网络请求
- **完整播放器**：播放/暂停、进度拖动、音量调节与静音
- **响应式布局**：适配桌面与手机屏幕，支持安全区域
- **无障碍**：按钮带有 `aria-label`、焦点样式与状态提示

## 使用方法

直接打开即可，无需安装或构建：

1. 在线访问：<https://ayanamiglow00.github.io/christmas-music-box/>
2. 或下载 `index.html` 后在浏览器中打开
3. 点击画面中的唱片，点亮圣诞树并播放音乐；展开完成后双击画面（触屏双击或按 `Esc` 亦可）可平滑返回唱片页，音乐继续播放

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `index.html` | 整个网页（HTML + CSS + JavaScript + 内嵌音频），零外部依赖 |
| `winter-music-box.jpg` | 配套的冬季主题图片素材 |
| `android/` | Android 原生 WebView 壳工程（无第三方依赖） |
| `desktop/` | Windows 桌面版 Tauri 工程 |
| `.github/workflows/build-release.yml` | 自动构建 APK 与 EXE 并发布到 Releases |
| `README.md` | 本说明文档 |

## 技术说明

- 纯 HTML / CSS / JavaScript，无框架、无构建工具
- 粒子渲染优先使用 WebGL（单次绘制调用完成整体变换），失败时回退 Canvas 2D
- 音频使用 `<audio>` 元素播放 data URI 内嵌的 MP3
- 桌面版使用 Tauri 2（Rust + 系统 WebView2），安卓版使用原生 `WebView` Activity，均为轻量封装
- 推送到 `main` 后由 GitHub Actions 自动构建并发布到 Releases

## 音乐版权

- 曲目：*Jingle Bells*（J. L. Pierpont，1857）
- 演奏：The President's Own United States Marine Band（公有领域）
- 来源：<https://archive.org/details/JingleBells_903>
