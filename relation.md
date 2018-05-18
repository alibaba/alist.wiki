# 联动

联动是表单领域不可回避的问题，复杂的联动常常让开发者抓耳挠腮，
NoForm通过If和Item/FormItem组件，提供最基础、使用的联动能力，助力开发者应对联动问题。

### If 怎么玩？

```jsx
    <Form>
        <FormItem name="username" label="姓名">
            <Input />
        </FormItem>
        <If when={(values, globalStatus, core) => {
            return values.username === 'bobby';
        }}>
            <div>确实是bobby</div>

            <If when={...} />
            <FormItem ... />
        </If>
    </Form>
```

如上所示，If通过when函数来判断是否显示，when的入参为：

* values 表单的值集合
* globalStatus 表单的全局状态
* core 表单核心

返回值为 `bool布尔值`

当values改变的时候，when就会去判断是否命中，如果命中就会重新渲染这部分。

> If支持嵌套If，如上述代码块所示，并且不限制返回的内容。

### Item/FormItem组件

Item/FormItem的唯一区别是后者具备UI ( suffix, prefix, label 等属性), 但是它们都共同接受`render`方法，用法如下：
```jsx
renderComboInfo = (values, core) => {
    const { username, age, gender } = values;
    return <div>{username} is a {age} year old {gender}</div> // 返回任意元素
}
...render方法
<Item render={this.renderComboInfo} />
```

一旦全局的值改变，就会触发`render`方法，此时开发者可以动态根据全局的值进拼装等操作。
