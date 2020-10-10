<- [工具集](https://github.com/DebugUself/du4proto/wiki/Tool)

# 最小工具链
~ 一个最小的嗯哼工具箱的嗯哼关系


## 现象

- 面对相同任务, 所有人使用的工具不同
- 导致问题诱发的姿势也各不相同
- 导致教练们回答时,也得先复现环境,以至不一定嗯哼的了
- 导致更加不自信的寻求其它工具
- 导致学习效能在无尽的工具探索中就嗯哼了

## 建议
~ 直接先统一, 在理解自如应用的基础上再创新出自己的组合

```
    Dashboard <-> [Gmail] <---+
       + ^         + ^        |
       v +         v +        v
    Repository +> Issue <-+ [Slack]
       ^ +        ^ ^ ^
Commit | |        | | +---+ [Zoom]
       + v        | |
      (SSH)       | |       [FireFox]
       + ^        | +------ (It's All Text)
       v +        v           |  |
      [git] <---> Wiki <------+  |
       ^ +                       |
       + v                       |
 local files                     |
        ^    [Vim][Leo][Atom]    |
        +--> [Sublime Text 3] ---+
             [jupyter Notebook]
```




## 进展

- [ ] 发现
- [ ] 尝试
- [ ] 教程增补
- [ ] 相互加强
- [ ] 形成公约
- [ ] 持续改良

## Sublime Text3
- 命令行快速打开 
  * [OS X Command Line – Sublime Text 3 Documentation](https://www.sublimetext.com/docs/3/osx_command_line.html)
- Markdown 表格快速生成
  * [vkocubinsky/SublimeTableEditor: This package is no more supported. I moved to vim.](https://github.com/vkocubinsky/SublimeTableEditor)
  * 表格内换行 [关于 Markdown 的一些奇技淫巧 — 码志](https://mazhuang.org/2017/09/01/markdown-odd-skills/)
  * [Emoji cheat sheet for GitHub, Basecamp and other services](https://www.webpagefx.com/tools/emoji-cheat-sheet/)
- 安装插件, 付费后安装非常容易: preferences -> package control -> install package -> search the package name -> choose it.
- 指数统计
  + [titoBouzout/WordCount: Real-time Word, Char, Line and Page counter, in the status-bar for the document, line or selection. Sublime Text](https://github.com/titoBouzout/WordCount)
  + 安装后会在左下角显示字数. 全选后就会显示所有的字数
- 引用这个小伙伴关于 Sublime text 的插件介绍很全. 
  - [如何优雅地使用Sublime Text | 晚晴幽草轩](https://jeffjade.com/2015/12/15/2015-04-17-toss-sublime-text/)

## Markdown -> docx
- [将Markdown文件转成word文件和PDF文件 - 闲亭信步（KISS） - CSDN博客](https://blog.csdn.net/tony1130/article/details/53667234)
```
$ pandoc -f markdown -t html legaltec/README.md | pandoc -f html -t docx -o output.docx
```

## Mac 命令行
- 历史命令的快速调用 
```
$!xx 
```
- 历史命令的检索
```
$control+R
$!序号
```
- [Linux中history历史命令使用方法详解 - 51CTO.COM](http://os.51cto.com/art/201205/335040.htm)

## (￣▽￣)
- 181217 lgh 添加 命令行的历史命令调用 
- 181130 lgh 添加 表格换行, 转 docx
- 181004 lgh 添加 Sublime Text3的几种用法
- 180204 lgh 添加 Sublime Text3
- 171216 醉舟 修改 ASCII-art图
- 170416 ZQ init.