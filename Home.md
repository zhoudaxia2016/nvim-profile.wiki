# 为什么使用nvim/vim而不是vscode

`vscode`应该已经非常火，且做到了开箱即用，又是基于`ts`的。

而最终选择使用`nvim/vim`的原因：

- 可以灵活搭配shell工具
- 模式编辑、`verb+noun`编辑方式。`vscode`通过`vim`插件也能实现，不过应该不是全功能实现
- 配置可以更加细致

基本都是个人喜好的因素，不能说哪种方式更加正确，只能说
去用符合个人哲学的。

选择`nvim`而不是`vim`的原因：`VimL`体验太糟糕了。

不是原因：
- 快。零配置的`nvim`当然快，但是配置了[lsp](/lsp%E4%BD%BF%E7%94%A8.md)，[treesitter](/treesitter%E4%BD%BF%E7%94%A8.md)等的`nvim`
可能比`vscode`更慢。
- 丰富的插件生态。**原则是尽量不使用插件**。