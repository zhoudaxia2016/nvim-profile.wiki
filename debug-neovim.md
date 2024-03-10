# debug neovim

## debug neovim source c code
安装依赖
```
apt install texinfo libmpc-dev
```

安装最新gdb
https://ftp.gnu.org/gnu/gdb/

编译安装gdb

### 调试已经运行的vim进程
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

可以用vim（这里指的不是neovim，不过neovim也复制了该插件到runtime了）的`termdebug`插件，
在vim中使用gdb调试。

另外，搜索可以调试的vim进程id，再引入termdebug插件来调试，我用了
fzf来方便这个流程。封装成了vim命令`FzfDebugVim`。

### 调试vim初始化
其实也可以用`termdebug`调试vim初始化。在vim中
```vim
packadd termdebug
termdebug nvim
```
会出现三个窗口
- gdb窗口。是一个`terminal buffer`，可以执行gdb命令
- program窗口。也是一个`terminal buffer `，可以查看debug的程序，这里就是`vim`
相当于在vim中的`terminal`又打开一个vim(好像可以无限套娃。。。)。
- 源代码窗口。这个才是真正的`vim buffer`。当在断点处停下时，会自动打开文件，跳转到断点所在位置。

## debug lua code
### 为什么修改runtime的lua代码，没有生效？
log调试是比较基础的调试方式，但是部分vim `runtime`下的lua文件，
我们修改了代码，缺没有生效（比如lua/vim/filetype.lua)。

原因是这些代码不是引入自`runtime`下的。它们是预编译好成`bytecode`，
直接由C执行的。为了性能优化。具体pr
https://github.com/neovim/neovim/pull/16631

下面讲下这是如何通过debug vim得到以上结论的。

首先我们可以通过`debug.getinfo`查看lua的函数信息，
可以得到函数是在哪个文件定义的。

执行`debug.getinfo(vim.filetype.match)`可以看到
`short_src = "vim/filetype.lua",`，和其他的lua函数有点不一样，
这个路径不是一个绝对路径。
所以我怀疑`vim.filetype`这个模块是直接执行C代码的。

另外，`vim._init_packages`也是和`vim.filetype`一样，修改代码不生效。
我们先搜一下`_init_packages`，在vim源码：`src/nvim/lua/executor.c`，
看到以下代码：
```c
static bool nlua_init_packages(lua_State *lstate, bool is_standalone)
  FUNC_ATTR_NONNULL_ALL
{
  // put builtin packages in preload
  lua_getglobal(lstate, "package");  // [package]
  lua_getfield(lstate, -1, "preload");  // [package, preload]
  for (size_t i = 0; i < ARRAY_SIZE(builtin_modules); i++) {
    ModuleDef def = builtin_modules[i];
    lua_pushinteger(lstate, (lua_Integer)i);  // [package, preload, i]
    lua_pushcclosure(lstate, nlua_module_preloader, 1);  // [package, preload, cclosure]
    lua_setfield(lstate, -2, def.name);  // [package, preload]

    if ((nlua_disable_preload && !is_standalone) && strequal(def.name, "vim.inspect")) {
      break;
    }
  }

  lua_pop(lstate, 2);  // []

  lua_getglobal(lstate, "require");
  lua_pushstring(lstate, "vim._init_packages");
  if (nlua_pcall(lstate, 1, 0)) {
    fprintf(stderr, "%s\n", lua_tostring(lstate, -1));
    return false;
  }

  return true;
}
```
这些代码，如果没有c是如何执行lua的知识，是完全看不懂的。
然后就是学习c语言和lua交互的知识。

#### c和lua交互总结
c是通过一个栈来和lua通讯的。这个栈在vim中就是`lstate`，它在vim源码中
无处不在，函数的第一个参数一般都是它。我们通过上面的代码来理解它。

`lua_getglobal(lstate, "package");  // [package]`
将一个lua全局变量package放到lstate顶部。

`lua_getfield(lstate, -1, "preload");  // [package, preload]`
获取栈顶（-1）的对象的preload属性，将其放到栈顶。
第二个参数-1是我们要找的对象在lstate的索引。-1是栈顶，1是栈底。-2就是从栈顶开始数，
第二个元素。第三个参数是要获取的key。

`lua_pushinteger(lstate, (lua_Integer)i);  // [package, preload, i]`
将数字i放到栈顶。

`lua_pushcclosure(lstate, nlua_module_preloader, 1);  // [package, preload, cclosure]`
将函数`nlua_module_preloader`放到栈顶。第三个参数1指的是从栈顶开始取，取一个元素
作为`nlua_module_preloader`的闭包数据（上面的i出栈，之前一直没有理解这里）。
其实就是将一个c函数放到栈顶。

`lua_setfield(lstate, -2, def.name);  // [package, preload]`
将上面的函数（栈顶元素）设置为从栈顶开始数，第二个元素（就是package.preload）的
属性`def.name`的值。然后函数出栈。

其实后面的注释就是栈的状态。

这个`builtin_modules`是什么呢，
`build/src/nvim/auto/lua/vim_module.generated.h`在源码这个文件中：
```c
static ModuleDef builtin_modules[] = {
  { "vim._init_packages", vim_dot__init_packages_module, sizeof vim_dot__init_packages_module },

  { "vim.inspect", vim_dot_inspect_module, sizeof vim_dot_inspect_module },

  { "vim._editor", vim_dot__editor_module, sizeof vim_dot__editor_module },

  { "vim.filetype", vim_dot_filetype_module, sizeof vim_dot_filetype_module },
```
也就是说上面的代码将package.preload['vim._init_packages']设置为`nlua_module_preloader`，
这个函数会执行`vim_dot__init_packages_module`，还有`vim.inspect`，`vim.filetype`也是如此。

package.preload是lua require时会搜索的地方。也就是说，当在lua中执行`require('vim.filetype')`，
会执行`vim_dot_filetype_module`。而`vim_dot_filetype_module`是：
```c
static const uint8_t vim_dot_filetype_module[] = {
   27,  76,  74,   2,  10, 187,   1,   0,   2,   8,   1,   7,   0,  32,  54,
    2,   0,   0,  45,   4,   0,   0,  66,   2,   2,   2,   7,   2,   1,   0,
```
这是啥？

这个`builtin_modules`是在源码build目录下的。它们是编译的中间产物？

我们搜索`static const uint8_t`可以找的这个文件：`src/nvim/generators/gen_char_blob.lua`

真相大白，我们看这一行：
```c
output = io.popen(luac:format(source_file), 'r'):read('*a')
```
`source_file`就是上面`builtin_modules`对应的几个runtime下的lua文件。
`luac:format(source_file)`我们可以直接打印它：
```bash
~/code/neovim/.deps/usr/bin/luajit -b -s ~/code/neovim/runtime/lua/vim/_init_packages.lua -   r
```

直接google下`luajit -b`就可以知道，这是将lua编译成字节码（具体是什么意思，还不太明白）。

结论：
vim编译时，将部分lua文件编译成字节码形式，执行时是直接通过c执行字节码，
并且不用作为runtime加载，优化了性能。但是，也让debug变麻烦了。


> [!TIP]
> 可以在文件源码`src/nvim/CMakeLists.txt`，搜索`vim.filetype`，然后删掉那一行，
> 重新编译安装。这样可以不将`vim.filetype`编译成字节码。