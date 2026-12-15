# WPFDevelopers
[![nuget-version](https://img.shields.io/nuget/v/WPFDevelopers.svg?color=red)](https://www.nuget.org/packages/WPFDevelopers/) [![Github stars](https://img.shields.io/github/stars/yanjinhuagood/WPFDevelopers)](https://github.com/yanjinhuagood/WPFDevelopers/stargazers)	 ![Downloads](https://img.shields.io/nuget/dt/WPFDevelopers?color=%23409EF)

This is a UI library for WPF developers based on WPF custom advanced controls. Welcome to use..

> [[Github](https://github.com/WPFDevelopersOrg/WPFDevelopers)]
> [[AtomGit](https://atomgit.com/WPFDevelopersOrg/WPFDevelopers)]
> [[Gitee](https://gitee.com/WPFDevelopersOrg/WPFDevelopers)]


## Usage

Step 1: Add nuget;
```cmd
Install-Package WPFDevelopers -IncludePrerelease
```
To update an existing project to the latest version, run:
```cmd
Update-Package WPFDevelopers -IncludePrerelease
```

Step 2: App.xaml Add the namespace:
```xml
xmlns:wd="https://github.com/WPFDevelopersOrg/WPFDevelopers"
```

Step 3: Add nodes to App.xaml;
- Note: wd:Resources must be placed after Theme.xaml
- By default, the Theme is set to Light (for Windows 10 and above) and will automatically switch between Light and Dark modes based on the system theme. If set to Default, it will follow the system theme.

- To manually set to Light mode, use Theme="Light".

- You can also customize the accent color using Color="Fuchsia" (for example, set to Fuchsia).

- Additionally, the corner radius of controls can be controlled via the Radius property (the default value is 4 on Windows 11).
```xml
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="pack://application:,,,/WPFDevelopers;component/Themes/Theme.xaml" />
                <wd:Resources Radius="4"/>
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
```

### Resources
- [Official Website](https://wpfdevelopersorg.github.io/WPFDevelopers)
- [Documentation (Chinese)](https://atomgit.com/WPFDevelopersOrg/WPFDevelopers/blob/master/docs/zh/getting-started.md)
- [Documentation (English)](https://github.com/WPFDevelopersOrg/WPFDevelopers/blob/master/docs/en/getting-started.md)
- [Repository (Github)](https://github.com/WPFDevelopersOrg/WPFDevelopers)
- [Repository (AtomGit)](https://atomgit.com/WPFDevelopersOrg/WPFDevelopers)
- [Download Demo(Github)](https://github.com/WPFDevelopersOrg/WPFDevelopers/releases)
- [Download Demo(AtomGit)](https://AtomGit.com/WPFDevelopersOrg/WPFDevelopers/releases)

QQ Group:929469013 | 340500857 | 458041663


>### WeChat Public Account: WPFDevelopers
>
>![](https://raw.githubusercontent.com/WPFDevelopersOrg/ResourcesCache/refs/heads/main/resources/wxgzh.jpg)
