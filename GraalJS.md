# 为什么选择GraalJS
通过KubeLoader，你可以使用更先进的GraalJS来作为KubeJS的JS引擎，你将能享受到如下好处：
* 更快的速度（是的，即便在非GraalVM环境下，GraalJS仍然具有性能优势，尤其在复杂任务上执行效率远超Rhino）
* 更先进的JS语法（Rhino只支持ES5和少部分ES6语法，而GraalJS直接支持ES2022+的现代JS语法。）

# 如何使用GraalJS

1.下载KubeLoader模组(版本≥0.0.9)：https://www.curseforge.com/minecraft/mc-mods/kubeloader

2.下载GraalJS模组:https://www.curseforge.com/minecraft/mc-mods/graaljs

3.启动游戏（在下载了GraalJS的情况下，默认使用GraalJS作为JS引擎）

4.（如果没成功）在/kubejs/config/kubeloaderconfig.toml中选择GraalJS。

5.如果成功使用GraalJS作为JS引擎，在脚本log中将会有`[INFO] [KubeLoader] JS Engine: Graaljs`

-----
## FAQ
在使用GraalJS作为JS引擎后，我需要修改脚本吗？

>不，我们旨在让GraalJS能完美兼容旧有脚本，包括Rhino独有的各种特性，这些都被复刻了。

GraalJS被内置在KubeLoader中码？

>并不，GraalJS是独立的模组，你需要自行去下载。

可以使用npm吗？

>不能，但你可以下载对应的js后手动加入ContentPack的脚本中。



