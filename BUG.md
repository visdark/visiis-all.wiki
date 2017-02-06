# webstorm

## 内存不足崩溃

> 具体办法：

> 找到WebStorm.exe.vmoptions这个文件，路径如下

> webstorm安装主目录>bin>WebStorm.exe.vmoptions

> 更改为

> 第二行：-Xms526m

> 第三行：-Xmx1024m

> （ps：这里-Xms最大值不能超过1024，否则webstorm将无法打开）

> 最后重启即可。


# ES6
## 全局和局部赋值问题

> .pipe(template({pkg: require('./package.json')}))