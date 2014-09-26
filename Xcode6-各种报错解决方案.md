## 新建工程

> 1. 新建工程推荐基于最新工程模板 [Bee-Xcode-Template](https://github.com/qfish/Bee-Xcode-Template)
> 2. ARC问题请使用 [xproj](https://github.com/qfish/xproj) 解决

## 已有项目错误处理

错误处理采取的方式是**更改编译选项**，即 `Target` 的 `Build Setting`，下面提到的解决办法，请在 `Build Setting` 搜索对应关键字，然后设置为对应的值。

Error|Keyword|Value
-----|-------|-----
`Confilcting types for echo` | `CLANG_ENABLE_MODULES`(Enable Modules) | `NO`
`direct accesses isa` | `CLANG_WARN_DIRECT_OBJC_ISA_USAGE ` | `NO`
`msgSend` | `ENABLE_STRICT_OBJC_MSGSEND`| `NO`

<hr/>

如果有别的错误导致无法编译通过，请提Issues，尽量会在第一时间解决。
