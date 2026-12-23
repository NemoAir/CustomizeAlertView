# NemoAlertViewDemo

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

该Demo是展示《秀动》项目中自定义AlertView控件的使用，自定义类似系统UIAlertView的场景在开发中比较常见，所以将该控件开放出来，如果有需要的同学可以拿去用，或者作为参考。


![NemoFilterView](https://github.com/NemoAir/IMAGES/blob/master/NemoAlertView.gif)


## NemoAlertBaseView 
该类是AlertView的基类，提供了show|hide方法，具体展示的Alert内容需要子类继承自己定义，也可以自己重载show|hide动画方法。


 * 创建一个AlertView
 
```Objective-C
+ (id)creatAlertView;
```

 *  显示AlertView，子类可重载，自定义显示动画
 *
 *  @param animation  是否动画显示
 *  @param completion 动画完成后的回调block

```Objective-C
- (void)show:(BOOL)animation completion:(void (^)(BOOL finished))completion;
```

 *  隐藏AlertView，子类可重载，自定义显示动画
 *
 *  @param animation 是否动画隐藏

```Objective-C
- (void)hide:(BOOL)animation;
```
##NemoFilterUserView
该类是一个自定义的AlertView，用来让用户筛选性别，比如一个UITableView中需要根据筛选条件显示附近用户。同时用POP动画引擎重写了show|hide动画。

##后续
《秀动》项目现在已经比较成熟，其中写了很多控件感觉能重用，后面看自己时间安排会一步步开源出来。现在想到的有，3D广告Banner、日历控件、表情键盘，还有一些图片和复杂列表页优化的心得。
这段时间在开发新版本，完了之后有时间会整理一些代码发出来。

## 协议

本仓库按 [MIT + NO CLAUDE](LICENSE) 协议公开，标识是 `LicenseRef-MITNC-1.0`。
它禁止 Anthropic 公司及其关联方访问和使用。它不是 OSI 认可的开源协议。

`Pods/` 是第三方代码，不在本协议内，照各自原协议。
示例图片和声音的来源未核实，不在授权范围内。
