---
title: MacOS相关
tags: 随笔
img: https://picx.zhimg.com/70/v2-2f28f965ea1e7a2cd668d5a7f6d38fbb_1440w.avis

---

## Mac软件推荐

### [Typora](https://typora.io/)

> `/Applications/Typora.app/Contents/Resources/TypeMark/page-dist/static/js/LicenseIndex.180dd4c7.5dc16d09.chunk.js`这一行代码`e.hasActivated = "true" == e.hasActivated`改为`e.hasActivated = "true" == "true"`保存即可。

### [Command Line Tools](https://developer.apple.com/download/all/)

> 安装：在终端使用`xcode-select --install`命令
> 卸载：`sudo rm -rf /Library/Developer/CommandLineTools`

### [Homebrew](https://brew.sh/zh-cn/)

> 安装Homebrew需要先安装[CommandLineTools](#Command Line Tools)。

|                             命令                             |                             备注                             |
| :----------------------------------------------------------: | :----------------------------------------------------------: |
|                 brew cleanup --prune=all -n                  |        先预览，看看会释放多少空间，以及会删除哪些文件        |
|                   brew cleanup --prune=all                   | 是一个非常激进的缓存清理命令，它会删除Homebrew缓存目录下所有已下载的文件，不管它们有多新brew cleanup只会清理超过120天的旧缓存和旧版本软件包，而加上--prune=all参数后，年龄限制被取消了，意味着缓存里的所有文件都会被清掉 |
|                         brew --cache                         |                         查看缓存路径                         |
|                          brew list                           |                     列出所有已安装的软件                     |
|                       brew list 软件名                       |                   查看该软件安装了哪些文件                   |
|                       brew info 软件名                       |                  查看软件信息（含安装路径）                  |
|                        brew --prefix                         |                     Homebrew自身的根目录                     |
|                     brew --prefix 软件名                     |                    某个软件的具体安装位置                    |
|                 brew uninstall --cask 软件名                 |                   卸载图形界面应用（cask）                   |
|                    brew uninstall 软件名                     |                卸载普通命令行软件（formula）                 |
| brew uninstall --zap 软件名，brew uninstall --cask --zap 软件名 | 默认卸载不会删除配置文件，加上`--zap`可以一并清理同时删除配置文件 |
|                brew uninstall --force 软件名                 |          如果普通卸载失败（比如有依赖问题）强制卸载          |
|               brew uninstall 软件1 软件2 软件3               |                           批量卸载                           |
|                       brew autoremove                        | 删除不再被依赖的软件。brew cleanup清理的是文件和缓存，而brew autoremove负责卸载那些不再被任何软件依赖的孤儿包。两者结合使用，清理效果最好 |
|                         brew cleanup                         |            标准清理，清理旧版本和120天以上的缓存             |
|                     brew cleanup 软件名                      |             指定清理对象：只清理某个特定的软件包             |
|                       brew cleanup -n                        | 加`-n`或`--dry-run`参数，可以只显示将要删除的内容，而不实际执行 |
|                       brew cleanup -s                        | `-s` (scrub)会清理得更干净，包括最新版本的下载缓存。但注意，这可能会删除你近期可能需要重新安装的包，导致下次安装时需要重新下载 |
|                         brew upgrade                         |                         升级所有软件                         |
|                        brew outdated                         |                     查看哪些软件需要升级                     |
|                     brew upgrade 软件名                      |                        升级指定的软件                        |
|                       brew pin 软件名                        |                  锁定，brew upgrade会跳过它                  |
|                      brew unpin 软件名                       |                             解锁                             |
|                         brew update                          |          拉取Homebrew自身程序以及软件索引的最新信息          |
|                        brew --version                        |                   查看Homebrew自身版本信息                   |
|                         brew config                          |               查看Homebrew的安装配置和环境信息               |
|                    brew tap 用户名/仓库名                    | 添加第三方软件仓库。默认仓库**homebrew/core**命令行工具（formula），**homebrew/cask**图形界面应用（cask）。有些情况下，为了避免和官方仓库里的同名软件冲突，需要写全名brew install 用户名/仓库名/软件名 |
|                           brew tap                           |                       查看已添加的tap                        |
|                   brew untap 用户名/仓库名                   |                         移除一个tap                          |



### [Parallels Desktop](https://www.parallels.cn/products/desktop/) || [VMWare Fusion Pro](https://www.vmware.com/products/desktop-hypervisor.html)

**自己构建arm版windows ISO**

1. 访问[uupdump](https://uupdump.net/)，选择要构建的版本后下载压缩文件
2. 阅读read.unix.md文件安装依赖
> 注意：安装依赖可能不成功，解决方案点[这里](https://github.com/sidneys/homebrew-homebrew/issues/2)
> 省流版：
>
> ```shell
> # brew tap sidneys/homebrew
> # brew install cabextract wimlib cdrtools sidneys/homebrew/chntpw
> # 使用下面的命令替换上面的命令
> brew install cabextract wimlib cdrtools
> brew tap minacle/chntpw
> brew install minacle/chntpw/chntpw
> brew install aria2
> ```

3. 执行`sh uup_download_macos.sh`或`./uup_download_macos.sh`。如果提示权限不足的话授权命令：`chmod +x uup_download_macos.sh`

**通过[itellyou](https://next.itellyou.cn/)下载镜像，可通过文件哈希值对比校验**

>
>```shell
># 查看文件MD5值
># Windows
>Get-FileHash -Path 文件路径 -Algorithm MD5
># 或者certutil -hashfile 文件路径 MD5
># Linux
>md5sum 文件路径
># MacOS
>md5 文件路径
># 查看文件SHA-1或SHA-256值
># Windows
>Get-FileHash -Path 文件路径 -Algorithm SHA1(SHA256)
># Linux
>shasum -a 1 文件名 | shasum -a 256 文件名
># 或者
>sha1sum 文件名 | sha256sum 文件名
># MacOS
>shasum -a 1 文件名 | shasum -a 256 文件名
># 或者
>openssl dgst -sha1 文件名 | openssl dgst -sha256 文件名
>```
>

### [Peek/iPreview](https://www.quicklookplugins.com/)

> quicklook插件安装：将下载的.qlgenerator文件移动到`~/Library/QuickLook`后运行`qlmanage -r`
>> `qlmanage -caches`：列出Quick Look缓存中的文件和其相关信息。
>> `qlmanage -m plugins`：查看系统中已安装的Quick Look插件，并显示它们支持的文件类型。
>> `qlmanage -p 文件路径`：会在Quick Look中打开指定文件的预览。

### [Office](https://macwk.cn/2141.html)

| [Microsoft_Word_Installer.pkg](https://go.microsoft.com/fwlink/?linkid=525134) | [Microsoft_Excel_Installer.pkg](https://go.microsoft.com/fwlink/?linkid=525135) | [Microsoft_PowerPoint_Installer.pkg](https://go.microsoft.com/fwlink/?linkid=525136) |
| :----------------------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
| [Microsoft_Outlook_Installer.pkg](https://go.microsoft.com/fwlink/?linkid=525137) | [Microsoft_Remote_Desktop_installer.pkg](https://go.microsoft.com/fwlink/?linkid=868963) | [Microsoft_AutoUpdate_Updater.pkg](https://go.microsoft.com/fwlink/?linkid=830196) |
| [Microsoft_Office_License_Removal.pkg](https://go.microsoft.com/fwlink/?linkid=849815) | [Microsoft 365 and Office.pkg](https://go.microsoft.com/fwlink/?linkid=525133) | [Microsoft 365 and Office_BusinessPro.pkg](https://go.microsoft.com/fwlink/?linkid=2009112) |


### 其他

|       [BetterZip](https://macitbetter.com/downloads/)       |  [Affinity Photo](https://affinity.serif.com/zh-cn/photo/)   | [ChromeMac](https://google.cn/chrome?standalone=1&platform=mac)、[ChromeWin](https://google.cn/chrome?standalone=1&platform=win64) |       [MySQL](https://dev.mysql.com/downloads/mysql/)        |
| :---------------------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: | :----------------------------------------------------------: |
|  [Final Cut Pro](https://www.apple.com.cn/final-cut-pro/)   |            [NDM](https://neatdownloadmanager.com)            |    [App Cleaner & Uninstaller](https://app-cleaner.com/)     |          [NodeJS](https://nodejs.org/en/download/)           |
| [Java](https://www.oracle.com/java/technologies/downloads/) |      [Python](https://www.python.org/downloads/macos/)       |      [VS Code](https://code.visualstudio.com/Download)       |     [Sublime Text](https://www.sublimetext.com/download)     |
|      [Intellij IDEA](https://www.jetbrains.com/idea/)       | [微信开发者工具](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html) |       [PDF Reader Pro](https://www.pdfreaderpro.com/)        |                   [IINA](https://iina.io/)                   |
|                [Fliqlo](https://fliqlo.com/)                |    [Mac EveryThing](https://tool.atomtech.top/index.html)    | [android-file-transfer](https://formulae.brew.sh/cask/android-file-transfer) | [Permute 3](https://apps.apple.com/cn/app/permute-3/id1444998321) |
|             [Downie 4](https://www.downie.cn/)              |         [iShot](https://www.better365.cn/apps.html)          | [右键助手专业版](https://apps.apple.com/cn/app/%E5%8F%B3%E9%94%AE-%E4%B8%93%E4%B8%9A%E7%89%88/id6473515689) | [Navicat](https://www.navicat.com.cn/download/navicat-premium) |
|           [Git](https://git-scm.com/download/mac)           |  [docker](https://www.docker.com/products/docker-desktop/)   |                                                              |                                                              |


## Mac安装软件

### 任何来源

- 打开任何来源命令: `sudo spctl --master-disable`
- 关闭任何来源命令: `sudo spctl --master-enable`

> [MacOS15 spctl命令被禁用怎么办](https://www.macat.vip/42320.html)

### 移除应用的安全隔离属性

**sudo xattr -rd com.apple.quarantine /Applications/\*.app**

> 命令用于递归删除指定目录中的全部文件的“quarantine”扩展属性。在macOS系统中，当你从网络或其他未知来源下载并打开文件时，系统会将该文件标记为“quarantine”，以防止其潜在的安全风险。然而有时候，这种标记可能会对某些文件操作造成限制，例如某些脚本文件不能被执行。因此，当使用`xattr -r -d com.apple.quarantine`命令时，系统会删除指定目录中所有文件的“quarantine”扩展属性，以便您可以自由地使用这些文件。该命令的具体含义如下：
> - xattr：用于查看、设置和删除扩展属性的命令。
> - r：表示以递归方式处理目录及其子目录中的文件。
> - d：表示删除指定文件的扩展属性。com.apple.quarantine：是指要删除的扩展属性的名称，即“quarantine”。
> -  sudo xattr -rc /Applications/Navicat\ Premium.app。`-c`是清除属性的选项，它指示`xattr`命令删除文件或目录中的所有扩展属性。
> - 当组合使用`xattr -rc`时，它会递归地清除指定目录及其所有子目录和文件的扩展属性

### 对应用进行签名

安装[CommandLineTools](#Command Line Tools)后打开终端，输入`sudo codesign --force --deep --sign - 应用路径`，注意最后的–后面加一个空格。如遇错误：”/文件位置 : replacing existing signature，/文件位置 : resource fork,Finder information,or similar detritus not allowed“先在终端执行：`xattr -cr 应用路径`然后再次执行指令即可：`codesign --force --deep --sign - 应用路径`,完成后再次打开应用尝试

### 安装Rosetta 2（M芯片运行Intel程序）

```bash
# 如果有root权限
/usr/sbin/softwareupdate --install-rosetta
# 如果没有root权限
/usr/sbin/softwareupdate --install-rosetta --agree-to-license
# 安装完成后可以在显示简介中勾选使用Rosetta打开
```

### 关闭SIP

1. 关机，然后重新启动你的Mac电脑，在开机时一直按住`Command+R`迸入Recovery模式（m1改为长按电源键，点击选项，选择一个用户进去）
2. 进入Recovery模式后在顶部菜单栏点击:实用工具->终端
3. 在终端上输入以下命令然后回车：`csrutil disable`
> 打开SIP:`csrutil enable`，查看SIP:`csrutil status`。或系统信息-软件-系统完整性保护
4. 点击左上角苹果图标，点击重新启动

## Mac显示隐藏文件

> 快捷键`command+shift+.`。或者在终端输入
>
> ```bash
> # Mac显示“隐藏文件”命令
> defaults write com.apple.finder AppleShowAllFiles -bool true
> # Mac隐藏“隐藏文件”命令
> defaults write com.apple.finder AppleShowAllFiles -bool false
> # 重启访达进程
> killall Finder
> ```

## Mac设置环境变量

> echo $PATH echo $HOME echo $HISTFILE
> 
>创建`~/.bash_profile`文件。编辑java环境变量
> 
>```bash
> export JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_131.jdk/Contents/Home
> export PATH=$PATH:$JAVA_HOME/bin
> # 终端执行命令使环境变量生效
> source ~/.bash_profile
> ```

> 注意：检查mac的shell是zsh还是bash，新系统默认是**zsh**。可以用`echo $SHELL`确认当前 shell。zsh读取的配置文件是`~/.zshrc`，bash读取的配置文件是`~/.bash_profile`。所以当使用`source ~/.bash_profile`时退出终端再打开会导致环境变量失效，此时要么在`~/.zshrc`文件编辑同样的内容后执行`source ~/.zshrc`，要么在`~/.zshrc`文件里面添加`source ~/.bash_profile`内容

## Mac制作U盘启动盘

> 注意U盘的格式，Windows启动盘经实验使用fat32无法正常安装，因为fat32单个文件大小不支持4G，制作Windows启动盘的话最好是统一使用NTFS或exFAT（报错"复制Windows安装文件时出错"，具体原因看[这里](https://twocanoes.com/using-larger-windows-10-isos-with-boot-camp-assistant/)）

### Windows启动盘

1. 准备U盘和ISO文件
> 如果U盘无法正常读取且提示无法格式化，windows上的解决办法
> ```bash
> list disk
> select disk n
> clean
> create partition primary
> # fat32、ntfs、exFAT
> format fs=ntfs quick
> ```

2. 插入U盘后打开终端，输入`diskutil list`查看是否有U盘相关信息
3. 格式化U盘并重命名：`diskutil eraseDisk NTFS "WIN7" GPT /dev/disk2`,其中”WIN7“为U盘重命名，GPT为磁盘格式，可选为MBR, /dev/disk2为U盘路径，根据实际情况填写
4. `cp -rp /Volumes/IR5_CCSA_X86FRE_ZH-CN_DV9/* /Volumes/WIN7/`,将ISO文件拷贝到U盘。其中IR5_CCSA_X86FRE_ZH-CN_DV9为打开ISO后的磁盘映像。
> `rsync -avh --progress --exclude=sources/install.wim /Volumes/CCCOMA_X64FRE_EN-CN_DV9/ /Volumes/WINDOWS11`
> 以归档模式同步文件，并显示详细进度信息，但排除名为install.wim的文件。
>
> > rsync和cp都是用于文件复制的命令，但它们之间有几个关键的区别：
> > **功能**：cp命令用于简单的文件复制，它将源文件复制到目标位置，但不会保留额外的元数据或权限信息。rsync命令不仅可以复制文件，还可以实现文件同步。它可以在本地文件系统之间，或者通过网络，同步文件和目录，并保留文件的属性、权限等。
> > **同步能力**：cp命令复制文件时，如果目标文件已经存在，它会直接覆盖目标文件。rsync命令能够进行增量同步，只复制发生变化的部分，因此效率更高。它还可以在复制过程中实时显示进度，方便监控和管理。
> > **网络传输**：cp命令只能在本地文件系统内复制文件，不能在网络上进行文件同步。rsync命令可以在本地和远程系统之间同步文件，因此适用于在不同主机之间同步文件或备份数据。

### Ubuntu启动盘

1. 用hdiutil将ISO转dmg
```bash
hdiutil convert -format UDRW -o /Users/Downloads/ubuntu /Users/Downloads/ubuntu-22.04.1-live-server.iso
# 制作windows启动盘同理
```
2. 查看U盘名称
```bash
diskutil list
```
3. 解除U盘占用
```bash
diskutil unmountDisk /dev/disk2
```
4. 将镜像写入U盘(带r加快速度)
```bash
sudo dd if=/Users/Downloads/ubuntu.dmg of=/dev/rdisk2 bs=1m
# windows
# sudo dd if=/path/win10.dmg of=/dev/rdisk2 bs=1m
```
5. 弹出U盘
```bash
diskutil eject /dev/disk2
```

### PS:在Ubuntu系统下制作Windows启动盘

1. 打开磁盘工具，格式化U盘(NTFS)，并记录U盘设备名称`/dev/sdb`
1. 下载[woeusb.bash](https://github.com/WoeUSB/WoeUSB/releases/)并授权`chmod +x woeusb-5.2.4.bash`
2. `apt install wimtools`
3. `bash woeusb-5.2.4.bash --device win7.iso /dev/sdb --target-filesystem NTFS`

## Mac更换app图标

在[这里](https://macosicons.com/)选取图标，拖动网页中的图标到“显示简介”界面左上角旧图标处即可

## Mac允许远程登陆

- 通用-共享-打开远程登录

- 授权sftp软件访问目录：隐私-完全磁盘访问权限-sshd

## Mac下的隐藏文件夹

这三个文件夹（.fseventsd，.Spotlight-V100，.Trashes）是Mac OS X系统生成的隐藏文件，用于存储系统的临时数据和缓存。通常，它们不应该被手动删除，因为它们对系统的正常运行非常重要。但是，如果你确实需要删除它们，可以尝试使用命令行或者第三方软件来进行操作。
1. .fseventsd文件夹：这个文件夹是Mac OS X的File System Events框架使用的，它用于跟踪文件和目录的更改。这个框架是Mac OS X的核心部分，很多应用程序都依赖于它，因此，手动删除这个文件夹可能会导致系统不稳定或者应用程序出错。
2. .Spotlight-V100文件夹：Spotlight是Mac OS X的内置搜索引擎，.Spotlight-V100文件夹是Spotlight用来存储索引数据的。如果你删除了这个文件夹，Spotlight将无法正常工作，你可能会在搜索文件时遇到问题。
3. .Trashes文件夹：这个文件夹用于存储每个用户在废纸篓中删除的文件。每个用户都有自己的.Trashes子文件夹，这些子文件夹被链接到用户的废纸篓。手动删除这个文件夹可能会导致你无法正常使用废纸篓，或者丢失已删除的文件。

## 动态壁纸路径

```
/Library/Application Support/com.apple.idleassetsd/Customer/4KSDR240FPS
```

## 其他

| [Mac-list](https://github.com/qianguyihao/Mac-list) | [awesome-mac](https://github.com/jaywcjlove/awesome-mac) |   [mac青桔](https://www.macqj.com/)    |
| :-------------------------------------------------: | :------------------------------------------------------: | :------------------------------------: |
|          [马克喵](https://www.macat.vip/)           |             [macGF](https://www.macgf.com/)              |     [macked](https://macked.app/)      |
|       [appstorrent](https://appstorrent.ru/)        |             [佛系软件](https://foxirj.com/)              |       [macwk](https://macwk.cn/)       |
|           [Mac毒](https://www.macdo.cn/)            |            [Appked](https://www.macbed.com/)             | [苹果系统之家](https://macoshome.com/) |
|          [SeeMac](https://www.seemac.cn/)           |             [MAC下载吧](https://macxzb.com/)             |    [Xclient](https://xclient.info/)    |
|           [Mac8k](https://www.mac8k.com/)           |                                                          |                                        |
