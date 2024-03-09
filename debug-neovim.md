# debug neovim

## debug neovim source c code
安装依赖
```
apt install texinfo libmpc-dev
```

安装最新gdb
https://ftp.gnu.org/gnu/gdb/

编译安装gdb

### 开始调试

一般不直接通过gdb运行vim，因为vim是一个交互程序，
一边调试一边运行比较不方便。

先启动vim，再通过`ps aux | grep vim` 找到vim进程id，
执行`gdb attach 进程id`来debug。

进入gdb控制台后，被debug的vim界面就会卡住，在gdb控制台执行`b 断点位置`设置断点后，
执行`c`继续运行vim。

现在可以在vim界面做一些操作来触发断点，触发断点后，在gdb控制台
可以查看vim现在的堆栈信息。

也可以直接在gdb控制台按`<ctrl-c>`打断vim运行，进入gdb命令界面。
应该相当于chrome的随机断点。

其实这就是调试c代码的方式，可以用来调试go，rust构建的可执行程序。

> [!TIP]
> vim构建需要构建debug版本的，否则gdb无法获取调试信息。调试其他语言
> 也是类似。

可以用vim（这里指的不是neovim，不过neovim也复制了该插件到runtime了）的termdebug插件，
在vim中使用gdb调试。

另外，搜索可以调试的vim进程id，再引入termdebug插件来调试，我用了
fzf来方便这个流程。封装成了vim命令`FzfDebugVim`。

## debug lua code