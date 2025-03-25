### 常见的 NSException 场景
- 非主线程刷新UI
- NSInvalidArgumentException
非法参数异常(NSInvalidArgumentException)是 Objective – C 代码最常出现的错误，所以平时在写代码的时候，需要多加注意，加强对参数的检查，避免传入非法参数导致异常，其中尤以nil参数为甚。

- NSRangeException
越界异常(NSRangeException)也是比较常出现的异常。

- NSGenericException
NSGenericException这个异常最容易出现在foreach操作中，在for in循环中如果修改所遍历的数组，无论你是add或remove，都会出错 “for in”,它的内部遍历使用了类似 Iterator进行迭代遍历，一旦元素变动，之前的元素全部被失效，所以在foreach的循环当中，最好不要去进行元素的修改动作，若需要修改，循环改为for遍历，由于内部机制不同，不会产生修改后结果失效的问题。

- NSInternalInconsistencyException
不一致导致出现的异常
比如NSDictionary当做NSMutableDictionary来使用，从他们内部的机理来说，就会产生一些错误
NSMutableDictionary *info = method return to NSDictionary type;
[info setObject:@“sxm” forKey:@”name”];
比如xib界面使用或者约束设置不当

- NSFileHandleOperationException
处理文件时的一些异常，最常见的还是存储空间不足的问题，比如应用频繁的保存文档，缓存资料或者处理比较大的数据:
所以在文件处理里，需要考虑到手机存储空间的问题。

- NSMallocException
这也是内存不足的问题，无法分配足够的内存空间
此外还有

- KVO Crash
移除未注册的观察者
重复移除观察者
添加了观察者但是没有实现-observeValueForKeyPath:ofObject:change:context:方法
添加移除keypath=nil
添加移除observer=nil

- unrecognized selector send to instance

[iOS/OSX Crash：崩溃日志报告](https://zhuanlan.zhihu.com/p/271096997)

[iOS/OSX Crash：异常类型](https://zhuanlan.zhihu.com/p/269371735)

[iOS/OSX Crash：捕捉异常](https://zhuanlan.zhihu.com/p/271282052)

[iOS Crash：函数调用栈](https://zhuanlan.zhihu.com/p/297941103)

[OSX Crash：为什么抛出异常时应用不崩溃](https://zhuanlan.zhihu.com/p/334938541)

ARM64汇编入门知识可以参考：[iOS需要了解的ARM64汇编](https://link.zhihu.com/?target=https%3A//www.jianshu.com/p/23a9110cff96)

[iOS Crash/崩溃/异常 捕获](https://www.jianshu.com/p/3f6775c02257)