RePlugin分为host与plugin包。所以针对RePlugin所做的配置。也分为了host与plugin包：

LastestVersion=[![](https://jitpack.io/v/yjfnypeu/Router-RePlugin.svg)](https://jitpack.io/#yjfnypeu/Router-RePlugin)


- 针对host：

```groovy
compile "com.github.yjfnypeu.Router-RePlugin:host:${LastestVersion}"
```
 **若使用框架所提供的UpdateRePluginCallbacks类做远程插件下载管理。则需要同时引入[UpdatePlugin](https://github.com/yjfnypeu/UpdatePlugin)框架使用。推荐使用！**
 
- 针对plugin:

```groovy
compile "com.github.yjfnypeu.Router-RePlugin:plugin:${LastestVersion}"
```