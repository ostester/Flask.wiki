```
1、定义一个response相应类，
2、app.reponse_class = myreponse
3、@app.route('/abc/')
   def abc()

将注册相应类的代码放在最后执行,可以解决 路由不加斜杠访问报错的问题
```
