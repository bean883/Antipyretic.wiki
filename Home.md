## 框架设计

#### 只做页面跳转，不管是activity还是fragment还是view

##### 1. 网页跳转原生页面
期望实现：

`
Antipyretic.loadUrl("scheme://host/path", context);
`
##### 2. 原生页面跳转原生页面
期望实现：

```
public interface TestRouter {

    @Uri("app://www.mgzf.com/test/group/{gid}/room/{cid}")
    Antipyretic openTest(@Path("gid") String a,
                        @Path("cid") String b,
                        @Query("type") String c,
                        @Query("score") String d);

    @Uri("app://www.mgzf.com/test/room")
    @Transition(enterAnim = R.anim.activity_open_in_bottom, exitAnim = R.anim.activity_open_out_bottom)
    Antipyretic openTestWithAnim(@Query("id") String a,
                            @Extra("extra") String b,
                            @Extra("testObj") TestObj obj);

    @RoutingUri("app://www.mgzf.com/test")
    @RoutingForResult(requestCode = 119)
    void openTestForResult();
}
```


```
Antipyretic.get().create(Service.class, context).loadPage(Object... params);
```
```
Antipyretic.get().create(Service.class, fragment).open();
```

##### uri默认会去查找manifest里注册的，如果找不到就去路由表RoutingTable（自动生成的一个类）查找对应的页面
##### 传递的参数、路由表 由 编译时注解 自动注入