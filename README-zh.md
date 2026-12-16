<div align="center">
  <img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/Logo.png" alt="WPFDevelopers" width="128" />
  <h1>WPFDevelopers</h1>
  <p>面向 WPF 应用的开源控件与主题库，帮助你更轻松地构建现代 Windows 桌面界面。</p>
  <p>
    <a href="https://wpfdevelopersorg.github.io/WPFDevelopers/">在线文档</a> ·
    <a href="docs/zh/getting-started.md">快速开始</a> ·
    <a href="docs/zh/mapview.md">MapView 指南</a> ·
    <a href="https://github.com/WPFDevelopersOrg/WPFDevelopers">GitHub</a> ·
    <a href="https://atomgit.com/WPFDevelopersOrg/WPFDevelopers">AtomGit</a> ·
    <a href="https://gitee.com/WPFDevelopersOrg/WPFDevelopers">Gitee</a>
  </p>
  <p>
    <a href="https://www.nuget.org/packages/WPFDevelopers"><img alt="NuGet version" src="https://img.shields.io/nuget/v/WPFDevelopers?label=NuGet" /></a>
    <a href="https://www.nuget.org/packages/WPFDevelopers"><img alt="NuGet downloads" src="https://img.shields.io/nuget/dt/WPFDevelopers?label=downloads" /></a>
    <a href="https://github.com/WPFDevelopersOrg/WPFDevelopers/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/WPFDevelopersOrg/WPFDevelopers" /></a>
    <a href="https://atomgit.com/WPFDevelopersOrg/WPFDevelopers"><img alt="AtomGit stars" src="https://atomgit.com/WPFDevelopersOrg/WPFDevelopers/star/badge.svg" /></a>
    <a href="https://gitee.com/WPFDevelopersOrg/WPFDevelopers"><img alt="Gitee stars" src="https://gitee.com/WPFDevelopersOrg/WPFDevelopers/badge/star.svg?theme=dark" /></a>
    <img alt="Visual Studio 2026" src="https://img.shields.io/badge/Visual%20Studio-2026-5C2D91" />
    <img alt=".NET Framework 4.0–.NET 10" src="https://img.shields.io/badge/.NET-Framework%204.0%20%E2%80%93%2010-512BD4" />
  </p>
</div>

## 项目简介

WPFDevelopers 为 WPF 项目提供常用控件、统一主题和丰富的交互示例。项目构建目标最高为 .NET 10；.NET 11 WPF 项目可使用 .NET 10 资产。各目标框架与环境要求请查看[快速开始文档](docs/zh/getting-started.md)。

| 主题与样式 | 常用控件 | 示例与扩展 |
| --- | --- | --- |
| Light / Dark 主题及主题色配置 | 按钮、输入、导航、图表、窗口等控件 | 配套示例项目，便于查看实现与组合方式 |

## 快速开始

从 NuGet 安装稳定版：

```powershell
Install-Package WPFDevelopers
```

体验最新功能可安装预览版：

```powershell
Install-Package WPFDevelopers -Pre
```

发布包含模板的 NuGet 包版本后，可使用包内模板创建新的 WPF 应用：

```powershell
dotnet new install WPFDevelopers --prerelease
dotnet new wpfdevelopers -n MyWpfApp
```

该命令会从 NuGet 安装或更新到最新版本（包括预览版）。`--prerelease` 需要 .NET 11 SDK；再次运行此命令即可更新模板。
模板默认创建 .NET 10 项目；如需 .NET 11，请添加 `--framework net11.0-windows`。

随后按[快速开始文档](docs/zh/getting-started.md)配置 `App.xaml`，并查看主题选项、控件用法和环境说明。

## 文档与资源

- [在线文档站](https://wpfdevelopersorg.github.io/WPFDevelopers/)
- [快速开始与 .NET 支持范围](docs/zh/getting-started.md)
- [MapView 地图控件指南](docs/zh/mapview.md)
- [示例项目源码](src/WPFDevelopers.Samples.Shared/ExampleViews/)
- [GitHub 仓库](https://github.com/WPFDevelopersOrg/WPFDevelopers) · [AtomGit](https://atomgit.com/WPFDevelopersOrg/WPFDevelopers) · [Gitee](https://gitee.com/WPFDevelopersOrg/WPFDevelopers)
- [WPFDevelopers.Avalonia](https://github.com/WPFDevelopersOrg/WPFDevelopers.Avalonia) — 跨平台原生客户端
- [wivaryn](https://github.com/wivaryn-apps/wivaryn) — 跨平台 Web 应用

本地预览文档站时，请在仓库根目录运行：

```powershell
python -m pip install -r requirements-docs.txt
python -m mkdocs serve
```

然后访问终端显示的地址。不要直接打开 `site/index.html`，浏览器的文件协议会限制全站搜索和部分页面功能。

## 控件预览

![WPFDevelopers 控件预览](https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Light.png)
![WPFDevelopers 控件预览](https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Dark.png)

完整控件与效果示例仍保留在下方图集中。示例中标注为 `DEMO` 的内容可能是示例专属实现或组合效果，不一定是库内置控件，请以对应源码为准。

<details>
<summary>展开完整示例图集及社区信息</summary>

<div align="center"><img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/Logo.png"/></div>

[English](https://github.com/WPFDevelopersOrg/WPFDevelopers/blob/master/README.md)

 ![dotnet-version](https://img.shields.io/badge/.net%20framework-%E2%89%A54.0-blue)    ![Visual Studio 2026](https://img.shields.io/badge/Visual%20Studio-2026-blueviolet) <a target="_blank" href="https://qm.qq.com/cgi-bin/qm/qr?k=B61RFy2vvpaKLEDxaW6NsDpPZA-eSyFh&jump_from=webapi"><img border="0" src="https://pub.idqqimg.com/wpa/images/group.png" alt="WPF开发者" title="WPF开发者"></a> [![码云](https://img.shields.io/badge/Gitee-%E7%A0%81%E4%BA%91-orange)](https://gitee.com/yanjinhua/WPFDevelopers.git)   [![Github](https://img.shields.io/badge/%20-github-%2324292e)](https://github.com/yanjinhuagood/WPFDevelopers)  <a href="https://www.nuget.org/packages/WPFDevelopers/">
        <img alt="nuget-version" src="https://img.shields.io/nuget/v/WPFDevelopers.svg?color=%23409EF"></img>
    </a>  <a href="https://www.nuget.org/packages/WPFDevelopers/">
        <img alt="nuget-version" src="https://img.shields.io/nuget/vpre/WPFDevelopers"></img>
    </a>  [![Github stars](https://img.shields.io/github/stars/yanjinhuagood/WPFDevelopers)](https://github.com/yanjinhuagood/WPFDevelopers/stargazers)	 [![AtomGIt Star](https://atomgit.com/WPFDevelopersOrg/WPFDevelopers/star/badge.svg)](https://atomgit.com/WPFDevelopersOrg/WPFDevelopers)![Downloads](https://img.shields.io/nuget/dt/WPFDevelopers?color=%23409EF)



## Welcome to WPFDevelopers

# 最新请使用 NuGet 预览版包

# [最新 WPFDevelopers .Net4.5 至 Net10.0 版本如何编译 👀](https://mp.weixin.qq.com/s/M8as_AsVAFsiImDhaX7TKQ)

# [下载完 WPFDevelopers 项目如何编译通过 👀](https://b23.tv/RTijGF8  )

### [Github](https://github.com/WPFDevelopersOrg) https://github.com/WPFDevelopersOrg

### [AtomGit](https://atomgit.com/WPFDevelopersOrg) https://atomgit.com/WPFDevelopersOrg

### [码云](https://gitee.com/WPFDevelopersOrg) https://gitee.com/WPFDevelopersOrg

### [ 文档中心 → 快速开始](docs/zh/getting-started.md)

示例导航中的蓝灰色 `DEMO` 标识表示示例专属实现或组合效果，并非 WD 内置控件，请参考示例源码。`DEMO` 与表示更新状态的 `NEW / UPDATE` 独立，同一项可以同时显示两类标识。

### 此项目包含了 微信公众号 《 WPF开发者》 日常开发分享，欢迎<kbd>Star</kbd>。

### 运行环境 Visual Studio 2026

<h1 align="center">系统架构图</h1>

![System Design](https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/WPFDevelopersFrameworkDiagram.svg)

### .Net Version
|  .Net Version   | Status  |
|  ----  | ----  |
| net40  | ✅ |
| net45  | ✅ |
| net451  | ✅ |
| net472  | ✅ |
| net48  | ✅ |
| net481  | ✅ |
| netcoreapp3.0  | ✅ |
| net5.0-windows  | ✅ |
| net8.0-windows  | ✅ |
| net10.0-windows  | ✅ |
| net11.0-windows  | 使用 net10.0-windows 资产 |

### 欢迎关注微信公众号

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/wxgzh.jpg"/>

### 支持者

<a href="https://github.com/Conscientious" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="Conscientious" src="https://avatars.githubusercontent.com/u/10725479?s=64&v=4"></a>   <a href="https://github.com/loridoo" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="loridoo" src="https://avatars.githubusercontent.com/u/5158233?v=4"></a>   <a href="https://github.com/yaunchen" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="yaunchen" src="https://avatars.githubusercontent.com/u/85333100?v=4"></a>   <a href="https://gitee.com/wang1170634186" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="王菅物" src="https://avatars.githubusercontent.com/u/45306236?v=4"></a>     <a href="https://github.com/brief103" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="清梦" src="https://avatars.githubusercontent.com/u/93604415?v=4"></a>    <a href="https://gitee.com/zhang_123456abc" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="zhangjingcheng" src="https://avatars.githubusercontent.com/u/93604433?v=4"></a>  <a href="https://github.com/dotnet9" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="dotnet9" src="https://avatars.githubusercontent.com/u/19390373?v=4"></a>   <a href="https://github.com/haijunluo" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="罗海钧" src="https://avatars.githubusercontent.com/u/38817861?v=4"></a>   <a href="https://gitee.com/ZJHome" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="左全" src="https://github.com/identicons/ZJHome.png"></a>

### 贡献者
<a href="https://github.com/yanjinhuagood" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="ChisterWu" src="https://avatars.githubusercontent.com/u/23089734?v=4"></a>
<a href="https://github.com/ChisterWu" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="ChisterWu" src="https://avatars.githubusercontent.com/u/28770378?v=4"></a>  <a href="https://github.com/huangjia2107" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="huangjia2107" src="https://avatars.githubusercontent.com/u/13675358?v=4"></a>  <a href="https://github.com/liukaishuang" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="liukaishuang" src="https://avatars.githubusercontent.com/u/25221289?v=4"></a>  <a href="https://github.com/TwilightLemon" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="TwilightLemon" src="https://avatars.githubusercontent.com/u/25076044?v=4"></a>    <a href="https://github.com/githowe" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="githowe" src="https://avatars.githubusercontent.com/u/31241366?v=4"></a>  <a href="https://github.com/LuGuangguang" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="LuGuangguang" src="https://avatars.githubusercontent.com/u/34500722?v=4"></a>  <a href="https://github.com/DinoChan" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="DinoChan" src="https://avatars.githubusercontent.com/u/6076257?v=4"></a>  <a href="https://github.com/mingyaodagege" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="mingyaodagege" src="https://avatars.githubusercontent.com/u/48346030?v=4"></a>  <a href="https://github.com/SFlyers" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="PettyHandSome" src="https://avatars.githubusercontent.com/u/16127328?v=4"></a>  <a href="https://github.com/choumengqizhigou" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="丑萌气质狗" src="https://avatars.githubusercontent.com/u/19163316?v=4"></a>   <a href="https://github.com/ptddqr" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="李伟" src="https://avatars.githubusercontent.com/u/24642606?v=4"></a>  <a href="https://github.com/SwaggyMacro" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="SwaggyMacro" src="https://avatars.githubusercontent.com/u/38845682?v=4"></a>  <a href="https://github.com/sw554227643" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" width="64px" alt="Archer" src="https://avatars.githubusercontent.com/u/44052801?v=4"></a>


### 特别鸣谢

| 贡献者 | 贡献 |
| :--- | :--- |
| [@HaHa-ZYK](https://github.com/HaHa-ZYK) | **项目质量守护者** :shield: - 感谢你持续提交了大量极其宝贵且高质量的 Issue，你的细致观察力是项目稳定的基石。 |
| [@wanghaodong24](https://github.com/wanghaodong24) | 感谢你持续提交了大量宝贵的 Issue |

### 捐助
如果您觉得我们的开源软件对你有所帮助，请扫下方二维码打赏我们一杯咖啡。
| 支付宝 | 微信 |
|----|-----|
|  <img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/Alipay.png"/>   |   <img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WeChatPay.png"/>   |


### 第一步：添加 NuGet

```
Install-Package WPFDevelopers
```

### 第二步：在 App.xaml 中增加节点
``` XML
xmlns:wd="https://github.com/WPFDevelopersOrg/WPFDevelopers"
```
``` XML
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                     <ResourceDictionary Source="pack://application:,,,/WPFDevelopers;component/Themes/Theme.xaml" />
 			<!--  需要注意 wd:Resources 必须在Theme.xaml后  -->
 			<!--
    			默认情况下，Theme 为 Light（适用于 Windows 10 及以上版本），
   				并会自动根据系统主题切换 Light 或 Dark 模式。
   				若设置为 Default，则会跟随系统主题。
   			-->

		    <!--
   				如需手动指定为 Light 模式，可使用 Theme="Light"。
   				您还可以通过 Color 属性自定义主题色，例如设置为 Color="Fuchsia"。
		    -->

		    <!--
   				此外，通过 Radius 属性可控制控件的圆角大小（Windows 11 默认为 4），
   				您可以根据需要调整该值，例如设置为 Radius="4" 以获得更大的圆角。
			 -->
				<wd:Resources Radius="4" />
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
```

### 第三步：添加命名空间

`xmlns:wd="https://github.com/WPFDevelopersOrg/WPFDevelopers"`

***
### BasicControls

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/BasicControls.png"/>
<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/BasicControlsTheme.gif"/>
<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/BasicControls01.gif"/>
<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/BasicControls02.gif"/>
<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/BasicControls03.gif"/>
<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/BasicControls04.gif"/>

----------
### Timeline

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Timeline.gif"/>

----------
### WaterfallPanel

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/WaterfallPanel.png"/>

----------
### ScrollNavigation

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/ScrollNavigation.png"/>

----------
### MapView
[点击观看 Bilibili 视频教程](https://www.bilibili.com/video/BV1bVhf64EL3/)

[点击观看 Bilibili 视频教程](https://www.bilibili.com/video/BV1Gupn6TEHm/?share_source=copy_web&vd_source=bc7c9998f5e2839230e0b66110ee1268)

----------
### MarkdownViewer

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/MarkdownViewer.gif"/>

----------
### SwitchTheme

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/SwitchTheme.gif"/>

----------
### CircleMenu

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/CircleMenu.gif"/>

----------
### Segmented

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Segmented.gif"/>

----------
### SplitButton

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/SplitButton.gif"/>

----------
### Carousel

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Carousel.gif"/>

----------
### OtpBox

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/OtpBox.gif"/>

----------
### GrayscaleEffect

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/GrayscaleEffect.gif"/>

----------
### DataGridFilter

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/DataGridFilter.gif"/>

----------
### SvgViewer

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/SvgViewer.gif"/>

----------
### Dial

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Dial.gif"/>

----------
### ScreenCaptureExt

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/ScreenCaptureExt.jpg"/>

----------
### MultiSelectComboBox

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/MultiSelectComboBox.jpg"/>

----------
### AllPath

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/AllPath.gif"/>

----------
### AnimatedGrid

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/AnimatedGrid.gif"/>

----------
### GestureUnlock

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/GestureUnlock.gif"/>

----------
### IconicThumbnail

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/IconicThumbnail.gif"/>

----------
### Snap

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Snap.gif"/>

----------
### NavScrollPanel

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/NavScrollPanel.gif"/>

----------
### Gauge

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Gauge.gif"/>

----------
### Toast

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Message.png"/>

----------
### DateRangePicker

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/DateRangePicker.gif"/>

----------

### Drawer

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Drawer.gif"/>

----------

### Spacing

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Spacing.gif"/>

----------
### NotifyIcon

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/NotifyIcon.gif"/>

----------
### ChartRadar
[文章地址：https://mp.weixin.qq.com/s/D-UTqSl1JfaVxYURn851SQ](https://mp.weixin.qq.com/s/D-UTqSl1JfaVxYURn851SQ)

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/ChartRadar.gif"/>


----------
### ChartLine
[文章地址：https://mp.weixin.qq.com/s/-LCea6ZM-_0DY8mvtbLzGg](https://mp.weixin.qq.com/s/-LCea6ZM-_0DY8mvtbLzGg)

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/ChartLine.gif"/>


----------
### ChartBar
[文章地址：https://mp.weixin.qq.com/s/ekkJhFK0e6vEv0FXsFye0A](https://mp.weixin.qq.com/s/ekkJhFK0e6vEv0FXsFye0A)

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/ChartBar.gif"/>

----------
### SearchText
[文章地址：https://mp.weixin.qq.com/s/iTIIUdwNhMeINq4dleQY3g](https://mp.weixin.qq.com/s/iTIIUdwNhMeINq4dleQY3g)

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/SearchText.gif"/>

----------
### ClearButton
[文章地址：https://mp.weixin.qq.com/s/iTIIUdwNhMeINq4dleQY3g](https://mp.weixin.qq.com/s/iTIIUdwNhMeINq4dleQY3g)

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/ClearButton.gif"/>

----------
### IPEditBox
[文章地址：https://mp.weixin.qq.com/s/1SeYjV_bxvFNFyP5IcpiLA](https://mp.weixin.qq.com/s/1SeYjV_bxvFNFyP5IcpiLA)
<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/IPEditBox.gif"/>

----------
### TransformLayout
[文章地址：https://mp.weixin.qq.com/s/zj1wBL3nqYGdHsp0Xe3u2Q](https://mp.weixin.qq.com/s/zj1wBL3nqYGdHsp0Xe3u2Q)
<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/TransformLayout.gif"/>

----------
### ScreenCaptureExt
[文章地址：https://mp.weixin.qq.com/s/LiPR-q404WS2VPEmn0W_fQ](https://mp.weixin.qq.com/s/LiPR-q404WS2VPEmn0W_fQ)
<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/ScreenCutNew.gif"/>

----------
### TimePicker
[文章地址：https://mp.weixin.qq.com/s/LiPR-q404WS2VPEmn0W_fQ](https://mp.weixin.qq.com/s/LiPR-q404WS2VPEmn0W_fQ)
<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/TimePicker.gif"/>

----------
### ColorPicker

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/ColorPicker.gif"/>

----------
### NumericBox

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/NumericBox.gif"/>

----------
### PathIcon

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/PathIcon.gif"/>

----------
### Window

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/window.jpg"/>

----------
### Message

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Message.gif"/>

----------
### Badge

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Badge.gif"/>

----------
### GrayscaleEffect

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/GrayscaleEffect.gif"/>

----------

### CropImage

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/CropImage.gif"/>

----------

### BreakCrumbBar

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/BreakCrumbBar.gif"/>

----------
### MultiSelectionSearchComboBox

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/MultiSelectionSearchComboBox.gif"/>

----------
### ScrollIntoView.IsPosition

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/ScrollIntoViewPosition.gif"/>

----------
### ControlLoading

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/ControlLoading.gif"/>

----------
### BasicControlLoading

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/BasicControlLoading.gif"/>

----------
### WindowMask

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/WindowMask.gif"/>

----------
### ControlMask

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/ControlMask.gif"/>

----------
### MultiSelectComboBox（下拉多选）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/MultiSelectComboBox.gif"/>

----------
### Step（步骤）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/step.gif"/>

----------
### Magnifier（放大镜）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Magnifier.gif"/>

----------
### GrayscaleEffect（灰度）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/GrayscaleEffect.gif"/>

----------
### NineGridView （视频查看器）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/NineGridView.gif"/>

----------
### CodeViewer（代码查看器）

<img src="resources/WPFDevelopersResource/CodeViewer.gif"/>

----------
### NotifyIcon（托盘）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/NotifyIcon.gif"/>
----------

### WindowAcrylicBlur（亚克力窗体）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/WindowAcrylicBlur.gif"/>
----------

### Barrage（WPF 弹幕）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Barrage.gif"/>


----------
### CanvasHandWriting（WPF Canvas平滑笔迹）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/CanvasHandWriting.gif"/>

----------

### Bubble（WPF泡泡控件）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Bubblle.gif"/>

----------

### PanningItems（WPF平移控件）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/PanningItems.gif"/>

----------
### Shake（WPF窗体抖动）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Shake.gif"/>


----------
### StarrySky（WPF星空动画）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/StarrySky.gif"/>


----------

### CropAvatar （WPF头像选择器）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/CropAvatar.gif"/>

----------

### ScreenCut （截屏）
<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/DrawInk.gif"/>
<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/DrawArrow.gif"/>

----------

### AnimationAudio （WPF实现音频播放动画）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/AnimationAudio.gif"/>

----------

### VerifyCode（WPF使用DrawingVisual绘制验证码）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/CheckCode.gif"/>

----------
### EdgeLight （WPF 实现边框跑马灯）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/EdgeLight.gif"/>

### DrawPrize（WPF 实现大转盘抽奖）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/DrawPrize.gif"/>

----------

### DesktopPlayVideo（WPF实现动态Windows桌面壁纸）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/DesktopPlayVideo.gif"/>

----------

### ImageCrop（WPF实现图片九宫格分块效果）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/CropControl.gif"/>

----------

### NumberCard（WPF实现3D翻转倒计时控件）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/NumberCard.gif"/>

----------

### CountdownTimer（倒计时动画）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/CountdownTimer.gif"/>
<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/CountdownTimerMultiColor.gif"/>

----------

### SpeedRockets（WPF实现加速火箭）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/SpeedRockets.gif"/>

----------

### SnowCanvas（WPF实现圣诞树雪花）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/SnowCanvas.gif"/>

----------

### WPFBreatheLight（WPF实现呼吸灯）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/BreatheLight.gif"/>

----------

### Thermometer（温度计）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Thermometer.gif"/>

----------

### RingLoading（酷酷的等待）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/RingLoading.gif"/>

----------

### RoundPicker（圆选择器）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/RoundPicker.gif"/>

----------

### LogoAnimation（登录动画）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/LogoAnimation.gif"/>

----------

### LineChart（折线图）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/LineChart.gif"/>

----------

### Window（窗体）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/MetroWindow.gif"/>

----------

### RainbowButtons（彩虹按钮）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/RainbowButtons.gif"/>

----------

### Ruler（刻度尺）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Ruler.gif"/>

----------

### ZooSemy（拟物旋转按钮）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/ZooSemy.gif"/>

----------


### DrawerMenu（抽屉菜单）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Win10Menu.gif"/>

----------

### SpotLight（聚光灯）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/SpotLight.gif"/>

----------

### TransitionPanel（过渡面板）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/TransitionPanel.gif"/>

----------

### OtherControl （火炬）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/TorchControl.gif"/>

----------

### FocusCarousel （轮播图二）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/FocusCarousel.gif"/>

----------

### CardCarousel （卡片轮播）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/CardCarousel.gif"/>

----------

### MasterCarousel （轮播图）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/MasterCarousel.gif"/>

----------

### ScrollViewerAnimation （滚动条带动画）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/ScrollViewer.gif"/>

----------

### RollLoading （等待动画）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/RollLoading.gif"/>

----------

### CycleLoading （等待动画）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/CycleLoading.gif"/>

----------

### Pagination （分页）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Pagination.gif"/>

----------
### TaskbarItemInfo （窗体任务栏角徽）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/TaskbarItemInfo.gif"/>

----------

### BallLoading （等待动画）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/BallLoading.gif"/>

----------

### PieSegment（WPF实现分段饼图示例）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/PieControl.gif"/>

----------

### WpfDashboard（WPF实现仪表盘（刻度跟随进度））

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Dashboard.gif"/>

----------

### WpfTimeLineControl（WPF实现时间轴（仿Gitee））

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/TimeLine.gif"/>

----------

### WpfCircularProgressBar（WPF实现环（圆）形进度条）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/CircularProgressBar.gif"/>

----------

### WpfCircularMenu（WPF实现环（圆）形菜单）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/CircularMenu.gif"/>

----------

### WpfPassword（WPF实现明文/密文切换）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/Passwrod.gif"/>

----------

### WpfChatEmojiText（WPF实现聊天Emoji+文本）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/ChatEmojiText.gif"/>

----------

### WPFSongWords（WPF实现歌词动画）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/SongWords.gif"/>

----------

### 例子文件：ThumbDragAndAngleExample.xaml  （WPF实现旋转控件并修改宽高）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/ElementAdorner.gif"/>

----------

### WpfBingMap（WPF使用MapControl加载高德地图）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/BingAMap.gif"/>

----------

### 3DAnimationNavigationBar（WPF实现3D菜单动画）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/AnimationNavigationBar3D.gif"/>

----------

### WpfRoundMenu（WPF实现圆形菜单）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/RoundMenu.gif"/>

----------

### CutImageSolution（WPF实现用户头像裁剪）

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/CutImage.gif"/>

<img src="https://gitee.com/WPFDevelopersOrg/MarkDownBlog/raw/master/resources/WPFDevelopersResource/CutImage1.gif"/>

----------


</details>
