# 构建器
KubeLoader提供了两个构建器用于构建ContentPack（文件夹形式）和ContentPack Mod（jar）。
## PackGen构建器
构建一个新的ContentPack需要编写PackMetaData：

可以通过PackGen提供的`createMetaData`方法来创建MetaData
```javascript
let metaData = PackGen.createMetaData("generater").build()
```
你可以使用链式调用方法来逐步添加元数据，如下：
```javascript
let metaData = PackGen.createMetaData("generater")
                .setAuthors(["WhiseNT"])
                .withName("测试名称")
                .withVersion("1.0.0")
                .withDescription("这是一个测试MetaData")
                .build()

```
而metaData中的依赖数据可以使用`createDependency`来创建，如下：
```javascript
let dependency = PackGen.createDependency('required', "kubejs")
                        .withSource('mod')
                        .withVersionRange("*")
                        .build()
```
