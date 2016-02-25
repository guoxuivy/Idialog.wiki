Welcome to the Idialog wiki!
==========================

Idialog对话框插件
-----

- 基于jquery
- 小巧
- 易于修改扩展

弹出框使用示例
-------

```javascript
var d = Idialog({
	top:100,
	width:500,
	content:$('#test'),
	init:function(body){
		//console.log(body);
	},
	ok:function(obj){
		//console.log(obj);
		return false;
	},
	cancel:true
});
```

tips使用示例
-------

```
Idialog.tips("message",3); //提示3秒后消失
```
