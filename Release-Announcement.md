# Unofficial Snap Packaging for Tidy: HTML parser and pretty printer. The grand daddy of HTML tools<br>Tidy的非官方Snap軟體包：HTML標記文件的解析、驗證與美化器
## Maintainence Links ##
* [x] [Snapcraft Forums](https://forum.snapcraft.io/t/unofficial-snap-packaging-for-tidy-html-parser-and-pretty-printer-the-grand-daddy-of-html-tools/6976)
* [x] [PTT #Linux](https://www.ptt.cc/bbs/Linux/M.1534932008.A.A3E.html)
* [x] [Ubuntu Forums](https://ubuntuforums.org/showthread.php?t=2399140) (Closed for staff review as of 2018/8/25, not editable)
* [x] [Ubuntu 正體中文社團](https://www.facebook.com/groups/ubuntu.zh.hant/permalink/2206539439401366/)
* [x] [Ubuntu 正體中文站](https://www.ubuntu-tw.org/modules/newbb/viewtopic.php?topic_id=107780)

## English ##
After days of development and testing, I am thrilled to announce that the unofficial packaging work of Tidy has finally reached its end.

<https://snapcraft.io/tidy>

[Tidy, or HTML Tidy](http://www.html-tidy.org), is an HTML parser, validator and pretty printer developed by Dave Raggett et. al., it can validate HTML/XML documents and beautify it with fine-grained customization options.

The main motivation of packaging Tidy as a snap is that the version shipped in Ubuntu 16.04 is a very old legacy version dated in late 2009, the application has been greatly improved since then and even uses a different version scheme and SCM system.  This snap provides the latest official and development(next) release of the `tidy` command-line utility in the stable and beta channels.

We are now in the process of contributing this work back to the upstream, [stay tuned](https://github.com/htacg/tidy-html5/issues/748) for more updates!

### How to Install ###
```
# Install Snap #
sudo snap install tidy

# Connect the Snap to Optional Interfaces #
## removable-media: For accessing files under `/media/*` and `/run/media/*`
sudo snap connect tidy:removable-media

```

### Related Links ###
* Packaging recipe source code  
  <https://github.com/Lin-Buo-Ren/tidy-snap>
* Upstream project  
  <http://html-tidy.org>

### Support ###
Please refer our project's issue tracker  
<https://github.com/Lin-Buo-Ren/tidy-snap/issues>

or create a new topic under `snap` category in the Snapcraft Forums  
<https://forum.snapcraft.io>

### Join Snapcrafters ###
<https://forum.snapcraft.io/t/join-snapcrafters/1325>

## Taiwanese Chinese ##
經過數天的開發與測試，我很高興地宣佈Tidy的非官方Snap軟體包的打包工作已經告一段落。

https://snapcraft.io/tidy

[Tidy，或是HTML Tidy](http://www.html-tidy.org)是一個由Dave Raggett等人所開發的HTML標記文件解析、驗證與美化器，它能夠檢查HTML/XML標記語言文件的正確性並以它精細的客製化設定選項來進行標記美化。

將Tidy打包為Snap軟體包的主要動機為其在Ubuntu 16.04上所提供的版本為截至2009年末非常老的舊式版本。此應用在其之後被大規模地改進，甚至使用了不同的發行版號式樣跟來源碼管理系統。此Snap軟體包於 stable 和 beta 頻道提供了最近期的官方與開發中 next 分支釋出版本的 `tidy` 命令列工具程式。

我們目前正在讓這份成果貢獻至Tidy上游，敬請[一同關注](https://github.com/htacg/tidy-html5/issues/748)！

### 如何安裝 ###
```
# 安裝Snap軟體 #
sudo snap install tidy

# 將Snap軟體連接到選用界面 #
## `removable-media`：用於存取位於 `/media/*` 與 `/run/media/*` 中的檔案
sudo snap connect tidy:removable-media
```

### 相關連結 ###
* 打包食譜來源碼  
  <https://github.com/Lin-Buo-Ren/tidy-snap>
* 上游專案  
  <http://html-tidy.org>

### 支援 ###
請參閱本專案的議題追蹤系統  
<https://github.com/Lin-Buo-Ren/tidy-snap/issues>

或是到 Snapcraft 論壇的 snap 主題類別中建檔新主題  
<https://forum.snapcraft.io>

### 成為 Snapcrafters 的一份子 ###
<https://forum.snapcraft.io/t/join-snapcrafters/1325>
