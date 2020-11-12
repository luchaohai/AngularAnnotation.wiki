## 关于上下文变量的优先级

`模版输入变量` > `模版引用变量` > `指令的上下文变量` > `模版对应组建类的实例`

### 模板输入变量

```html
<ul>
  <li *ngFor="let customer of customers">{{customer.name}}</li>
</ul>
```

这里由 **let** 关键字创建的 **customer** 就是模板输入变量。

作用域：当前内置结构型指令的模板内

### 模版引用变量

```html
<label>Type something:
  <input #customerInput>{{customerInput.value}}
</label>
```

这里的 **#customerInput** 就是声明了 **customerInput** 的变量来引用 `<input>` 元素

作用域：整个模板

## 指令的上下文变量

> 这块还在探索中……

## 模版对应组建类的实例

这里不用多说

相关资料：

[Angular-个人整理](https://juejin.im/post/6844903726847623175)