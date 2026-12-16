<div align="center">
  <img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/Logo.png" alt="WPFDevelopers" width="128" />
  <h1>WPFDevelopers</h1>
  <p>An open-source control and theme library for building modern WPF desktop applications.</p>
  <p>
    <a href="https://wpfdevelopersorg.github.io/WPFDevelopers/">Documentation</a> ·
    <a href="docs/en/getting-started.md">Quick start</a> ·
    <a href="docs/en/mapview.md">MapView guide</a> ·
    <a href="https://github.com/WPFDevelopersOrg/WPFDevelopers">GitHub</a> ·
    <a href="https://atomgit.com/WPFDevelopersOrg/WPFDevelopers">AtomGit</a> ·
    <a href="https://gitee.com/WPFDevelopersOrg/WPFDevelopers">Gitee</a> ·
    <a href="README-zh.md">中文</a>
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

## About

WPFDevelopers provides reusable controls, application-wide themes, and interactive samples for WPF projects. It builds assets through .NET 10; .NET 11 WPF applications can consume the .NET 10 asset. See the [quick start guide](docs/en/getting-started.md) for framework and environment details.

| Themes | Controls | Samples |
| --- | --- | --- |
| Light / Dark themes and customizable accent colors | Buttons, inputs, navigation, charts, windows, and more | Sample applications with implementation and composition examples |

## Quick start

Install the stable NuGet package:

```powershell
Install-Package WPFDevelopers
```

To try the latest features, install the preview package:

```powershell
Install-Package WPFDevelopers -Pre
```

After a package version containing the template is published, create a new WPF application with:

```powershell
dotnet new install WPFDevelopers --prerelease
dotnet new wpfdevelopers -n MyWpfApp
```

This installs or updates the template to the latest NuGet package, including prereleases. The `--prerelease` option requires the .NET 11 SDK; run the command again whenever you want to update the template.

The template targets .NET 10 by default. To create a .NET 11 app, pass `--framework net11.0-windows`.

Then follow the [quick start guide](docs/en/getting-started.md) to configure `App.xaml` and use the controls.

## Documentation and resources

- [Online documentation](https://wpfdevelopersorg.github.io/WPFDevelopers/)
- [Quick start and supported .NET versions](docs/en/getting-started.md)
- [MapView guide](docs/en/mapview.md)
- [Sample project source](src/WPFDevelopers.Samples.Shared/ExampleViews/)
- [GitHub](https://github.com/WPFDevelopersOrg/WPFDevelopers) · [AtomGit](https://atomgit.com/WPFDevelopersOrg/WPFDevelopers) · [Gitee](https://gitee.com/WPFDevelopersOrg/WPFDevelopers)
- [WPFDevelopers.Avalonia](https://github.com/WPFDevelopersOrg/WPFDevelopers.Avalonia) — cross-platform native client
- [wivaryn](https://github.com/wivaryn-apps/wivaryn) — cross-platform web app
- [中文 README](README-zh.md)

To preview the documentation locally, run from the repository root:

```powershell
python -m pip install -r requirements-docs.txt
python -m mkdocs serve
```

Open the address printed in the terminal. Do not open `site/index.html` directly: the file protocol restricts site search and some page features.

## Control preview

![WPFDevelopers control preview](https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Light.png)
![WPFDevelopers control preview](https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Dark.png)

The full collection of control demos and animated previews is preserved below. Items marked `DEMO` may be sample-only implementations or compositions rather than built-in WD controls; refer to the corresponding source.

<details>
<summary>Show the full demo gallery and community information</summary>

<div align="center"><img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/Logo.png"/></div>

[中文](https://gitee.com/WPFDevelopersOrg/WPFDevelopers/blob/master/README-zh.md)

 ![dotnet-version](https://img.shields.io/badge/.net%20framework-%E2%89%A54.0-blue)  ![Visual Studio 2026](https://img.shields.io/badge/Visual%20Studio-2026-blueviolet)  [![Github](https://img.shields.io/badge/%20-github-%2324292e)](https://github.com/yanjinhuagood/WPFDevelopers)   <a href="https://www.nuget.org/packages/WPFDevelopers/">
        <img alt="nuget-version" src="https://img.shields.io/nuget/v/WPFDevelopers.svg?color=%23409EF"></img>
    </a>   <a href="https://www.nuget.org/packages/WPFDevelopers/">
        <img alt="nuget-version" src="https://img.shields.io/nuget/vpre/WPFDevelopers"></img>
    </a>  [![Github stars](https://img.shields.io/github/stars/yanjinhuagood/WPFDevelopers)](https://github.com/yanjinhuagood/WPFDevelopers/stargazers)	 ![Downloads](https://img.shields.io/nuget/dt/WPFDevelopers?color=%23409EF)  [![AtomGIt Star](https://atomgit.com/WPFDevelopersOrg/WPFDevelopers/star/badge.svg)](https://atomgit.com/WPFDevelopersOrg/WPFDevelopers)




## Welcome to WPFDevelopers

# __Please use the preview Nuget package for the latest__

# [How to compile 👀](https://b23.tv/RTijGF8  )


### [Github](https://github.com/WPFDevelopersOrg) https://github.com/WPFDevelopersOrg

### [AtomGit](https://atomgit.com/WPFDevelopersOrg) https://atomgit.com/WPFDevelopersOrg

### [码云](https://gitee.com/WPFDevelopersOrg) https://gitee.com/WPFDevelopersOrg

###  [Documentation Center → Quick Start](docs/en/getting-started.md)

The sample navigation marks sample-only implementations and composed effects with a blue-gray `DEMO` badge. These are not built-in WD controls; refer to the sample source. `DEMO` is independent of `NEW` / `UPDATE`, so both badges can appear on the same item.

###  Visual Studio 2026

<h1 align="center">System Design</h1>

![System Design](https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/WPFDevelopersFrameworkDiagram.svg)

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
| net11.0-windows  | Compatible with net10.0-windows asset |

### Donate
If you think our open source software is helpful to you, please scan the QR code below and give us a cup of coffee.
| Alipay | WeChat pay |
|----|-----|
|  <img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/Alipay.png"/>   |   <img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WeChatPay.png"/>   |

### Backers

<a href="https://github.com/Conscientious" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="Conscientious" src="https://avatars.githubusercontent.com/u/10725479?s=64&v=4"></a>   <a href="https://github.com/loridoo" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="loridoo" src="https://avatars.githubusercontent.com/u/5158233?v=4"></a>   <a href="https://github.com/yaunchen" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="yaunchen" src="https://avatars.githubusercontent.com/u/85333100?v=4"></a>   <a href="https://gitee.com/wang1170634186" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="王菅物" src="https://avatars.githubusercontent.com/u/45306236?v=4"></a>    <a href="https://github.com/brief103" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="清梦" src="https://avatars.githubusercontent.com/u/93604415?v=4"></a>    <a href="https://gitee.com/zhang_123456abc" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="zhangjingcheng" src="https://avatars.githubusercontent.com/u/93604433?v=4"></a>   <a href="https://github.com/dotnet9" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="dotnet9" src="https://avatars.githubusercontent.com/u/19390373?v=4"></a>
    <a href="https://github.com/haijunluo" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="罗海钧" src="https://avatars.githubusercontent.com/u/38817861?v=4"></a>   <a href="https://gitee.com/ZJHome" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="左全" src="https://github.com/identicons/ZJHome.png"></a>

### Contributors
<a href="https://github.com/yanjinhuagood" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="ChisterWu" src="https://avatars.githubusercontent.com/u/23089734?v=4"></a>
<a href="https://github.com/ChisterWu" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="ChisterWu" src="https://avatars.githubusercontent.com/u/28770378?v=4"></a>  <a href="https://github.com/huangjia2107" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="huangjia2107" src="https://avatars.githubusercontent.com/u/13675358?v=4"></a>  <a href="https://github.com/liukaishuang" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="liukaishuang" src="https://avatars.githubusercontent.com/u/25221289?v=4"></a>   <a href="https://github.com/TwilightLemon" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="TwilightLemon" src="https://avatars.githubusercontent.com/u/25076044?v=4"></a>  <a href="https://github.com/githowe" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="githowe" src="https://avatars.githubusercontent.com/u/31241366?v=4"></a>  <a href="https://github.com/LuGuangguang" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="LuGuangguang" src="https://avatars.githubusercontent.com/u/34500722?v=4"></a> <a href="https://github.com/DinoChan" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="DinoChan" src="https://avatars.githubusercontent.com/u/6076257?v=4"></a> <a href="https://github.com/mingyaodagege" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="mingyaodagege" src="https://avatars.githubusercontent.com/u/48346030?v=4"></a>   <a href="https://github.com/SFlyers" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="PettyHandSome" src="https://avatars.githubusercontent.com/u/16127328?v=4"></a>  <a href="https://github.com/choumengqizhigou" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="丑萌气质狗" src="https://avatars.githubusercontent.com/u/19163316?v=4"></a>  <a href="https://github.com/ptddqr" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="李伟" src="https://avatars.githubusercontent.com/u/24642606?v=4"></a>  <a href="https://github.com/SwaggyMacro" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="SwaggyMacro" src="https://avatars.githubusercontent.com/u/38845682?v=4"></a>  <a href="https://github.com/guanguanchuangyu" target="_blank"><img style="border-radius:50%; width:64px; height:64px; object-fit:cover;" alt="guanguanchuangyu" src="https://avatars.githubusercontent.com/u/25916858?v=4"></a>

| contributor | contribution |
| :--- | :--- |
| [@HaHa-ZYK](https://github.com/HaHa-ZYK) | **Project Quality Guardian** :shield: - Thank you for continuously submitting a large number of extremely valuable and high-quality issue reports. Your meticulous observation skills are the cornerstone of project stability. |
| [@wanghaodong24](https://github.com/wanghaodong24) | Thank you for consistently submitting high-quality issues |

### This is a UI library for WPF developers based on WPF custom advanced controls. Welcome to use..

### How to use

### Step 1: Add NuGet
```
Install-Package WPFDevelopers
```
### Step 2: Add nodes to App.xaml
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
   				此外，通过 Radius 属性可控制控件的圆角大小（Windows 11 默认为 4）。
			 -->
				<wd:Resources Radius="4" />
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
```

### Step 3: Add the namespace

`xmlns:wd="https://github.com/WPFDevelopersOrg/WPFDevelopers"`

----------
### Timeline

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Timeline.gif"/>

----------
### WaterfallPanel

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/WaterfallPanel.png"/>

----------
### ScrollNavigation

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/ScrollNavigation.png"/>

----------
### MapView

<video src="https://raw.githubusercontent.com/WPFDevelopersOrg/ResourcesCache/main/resources/WPFDevelopersResource/MapView.mp4" controls width="600"></video>

<video src="https://raw.githubusercontent.com/WPFDevelopersOrg/ResourcesCache/main/resources/WPFDevelopersResource/MapView_N.mp4" controls width="600"></video>

----------
### MarkdownViewer

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/MarkdownViewer.gif"/>

----------
### SwitchTheme

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/SwitchTheme.gif"/>

----------
### CircleMenu

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/CircleMenu.gif"/>

----------
### Segmented

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Segmented.gif"/>

----------
### SplitButton

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/SplitButton.gif"/>

----------
### Carousel

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Carousel.gif"/>

----------
### OtpBox

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/OtpBox.gif"/>

----------
### GrayscaleEffect

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/GrayscaleEffect.gif"/>

----------
### DataGridFilter

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/DataGridFilter.gif"/>

----------
### SvgViewer

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/SvgViewer.gif"/>

----------
### Dial

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Dial.gif"/>

----------
### MultiSelectComboBox

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/MultiSelectComboBox.jpg"/>

----------
### ScreenCaptureExt

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/ScreenCaptureExt.jpg"/>

----------
### AllPath

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/AllPath.gif"/>

----------
### AnimatedGrid

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/AnimatedGrid.gif"/>

----------
### GestureUnlock

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/GestureUnlock.gif"/>

----------
### IconicThumbnail

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/IconicThumbnail.gif"/>

----------
### Snap

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Snap.gif"/>

----------
### NavScrollPanel

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/NavScrollPanel.gif"/>

----------
### Gauge

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Gauge.gif"/>

----------
### Toast

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Message.png"/>

----------
### DateRangePicker

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/DateRangePicker.gif"/>

----------
### Drawer

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Drawer.gif"/>

----------
### Spacing

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Spacing.gif"/>

----------
### NotifyIcon

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/NotifyIcon.gif"/>

----------
### ChartRadar

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/ChartRadar.gif"/>

----------
### ChartLine

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/ChartLine.gif"/>

----------
### ChartBar

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/ChartBar.gif"/>

----------
### SearchText

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/SearchText.gif"/>

----------
### ClearButton

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/ClearButton.gif"/>

----------
### IPEditBox

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/IPEditBox.gif"/>

----------
### TransformLayout

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/TransformLayout.gif"/>

----------
### ScreenCaptureExt

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/ScreenCutNew.gif"/>

----------
### TimePicker

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/TimePicker.gif"/>

----------
### ColorPicker

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/ColorPicker.gif"/>

----------
### NumericBox

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/NumericBox.gif"/>

----------
### PathIcon

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/PathIcon.gif"/>

----------
### Window

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/window.jpg"/>

----------
### Badge

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Badge.gif"/>

----------
### GrayscaleEffect

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/GrayscaleEffect.gif"/>

----------

### CropImage

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/CropImage.gif"/>

----------
### BreakCrumbBar

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/BreakCrumbBar.gif"/>

----------
### MultiSelectionSearchComboBox

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/MultiSelectionSearchComboBox.gif"/>

----------
### ScrollIntoView.IsPosition

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/ScrollIntoViewPosition.gif"/>

----------
### ControlLoading

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/ControlLoading.gif"/>

----------
### BasicControlLoading

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/BasicControlLoading.gif"/>

----------
### WindowMask

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/WindowMask.gif"/>

----------
### ControlMask

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/ControlMask.gif"/>

----------
### MultiSelectComboBox

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/MultiSelectComboBox.gif"/>

----------
### Step

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/step.gif"/>

----------
### Magnifier

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Magnifier.gif"/>

----------
### GrayscaleEffect

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/GrayscaleEffect.gif"/>

----------
### NineGridView

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/NineGridView.gif"/>

----------
### CodeViewer

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/CodeViewer.gif"/>

----------
### NotifyIcon

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/NotifyIcon.gif"/>

----------
### WindowAcrylicBlur

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/WindowAcrylicBlur.gif"/>

----------
### Barrage

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Barrage.gif"/>


----------
### CanvasHandWriting

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/CanvasHandWriting.gif"/>


----------
### Bubble

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Bubblle.gif"/>


----------
### PanningItems

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/PanningItems.gif"/>


----------
### Shake

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Shake.gif"/>


----------
### StarrySky

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/StarrySky.gif"/>


----------
### CropAvatar

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/CropAvatar.gif"/>


----------

### ScreenCut
<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/DrawInk.gif"/>
<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/DrawArrow.gif"/>

----------

### AnimationAudio

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/AnimationAudio.gif"/>

----------

### VerifyCode

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/CheckCode.gif"/>

----------

### EdgeLight

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/EdgeLight.gif"/>

----------

### DrawPrize

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/DrawPrize.gif"/>

----------

### DesktopPlayVideo

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/DesktopPlayVideo.gif"/>

----------

### ImageCrop

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/CropControl.gif"/>

----------

### NumberCard

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/NumberCard.gif"/>

----------

### CountdownTimer

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/CountdownTimer.gif"/>
<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/CountdownTimerMultiColor.gif"/>

----------

### SpeedRockets

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/SpeedRockets.gif"/>

----------

### SnowCanvas

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/SnowCanvas.gif"/>

----------

### WPFBreatheLight

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/BreatheLight.gif"/>

----------

### Thermometer

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Thermometer.gif"/>

----------

### RingLoading

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/RingLoading.gif"/>

----------

### RoundPicker

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/RoundPicker.gif"/>

----------

### LogoAnimation

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/LogoAnimation.gif"/>

----------

### LineChart

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/LineChart.gif"/>

----------


### RainbowButtons

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/RainbowButtons.gif"/>

----------

### Ruler

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Ruler.gif"/>

----------

### ZooSemy

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/ZooSemy.gif"/>

----------

### BasicBarChart

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/BasicBarChart.gif"/>

----------

### RadarChart

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/RadarCha.gif"/>

----------

### DrawerMenu

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Win10Menu.gif"/>

----------

### SpotLight

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/SpotLight.gif"/>

----------

### TransitionPanel

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/TransitionPanel.gif"/>

----------

### OtherControl

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/TorchControl.gif"/>

----------

### FocusCarousel

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/FocusCarousel.gif"/>

----------

### CardCarousel

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/CardCarousel.gif"/>

----------

### MasterCarousel

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/MasterCarousel.gif"/>

----------

### ScrollViewerAnimation

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/ScrollViewer.gif"/>

----------

### RollLoading

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/RollLoading.gif"/>

----------

### CycleLoading

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/CycleLoading.gif"/>

----------

### Pagination

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Pagination.gif"/>

----------

### TaskbarItemInfo

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/TaskbarItemInfo.gif"/>

----------

### BallLoading

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/BallLoading.gif"/>

----------

### PieSegment

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/PieControl.gif"/>

----------

### WpfDashboard

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Dashboard.gif"/>

----------

### WpfTimeLineControl

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/TimeLine.gif"/>

----------

### WpfCircularProgressBar

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/CircularProgressBar.gif"/>

----------

### WpfCircularMenu

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/CircularMenu.gif"/>

----------

### WpfPassword

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/Passwrod.gif"/>

----------

### WpfChatEmojiText

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/ChatEmojiText.gif"/>

----------

### WPFSongWords

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/SongWords.gif"/>

----------

### ThumbDragAndAngleExample.xaml

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/ElementAdorner.gif"/>

----------

### WpfBingMap

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/BingAMap.gif"/>

----------

### NavMenu3D

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/AnimationNavigationBar3D.gif"/>

----------

### WpfRoundMenu

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/RoundMenu.gif"/>

----------

### CutImageSolution

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/CutImage.gif"/>

<img src="https://github.com/WPFDevelopersOrg/ResourcesCache/raw/main/resources/WPFDevelopersResource/CutImage1.gif"/>

----------


</details>
