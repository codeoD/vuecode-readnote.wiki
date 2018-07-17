Welcome to the vuecode-readnote wiki!



#### 1. cached
代码:
<pre>
function cached (fn) {
  var cache = Object.create(null);
  return (function cachedFn (str) {
    var hit = cache[str];
    return hit || (cache[str] = fn(str))
  })
}
</pre>

官方注释：创建一个纯函数的缓存版本

理解：cached函数接收一个纯函数fn（相同的参数具有相同的执行结果的函数），创建一个全空对象cache（不具有任何属性和方法），并返回一个使用这个全空对象的函数cachedFn。cachedFn接收一个参数str，如果cache对象具有以str为属性的值（非null非undefined），则直接返回该值，否则执行函数fn，并将结果赋值给cache[str]后返回该值。

难点：变量作用域

用例：
<pre>
function cached (fn) {
  var cache = Object.create(null);
  return (function cachedFn (str) {
    var hit = cache[str];
    console.log(cache)
    return hit || (cache[str] = fn(str))
  })
}
var capitalize = cached(function (str) {
  return str.charAt(0).toUpperCase() + str.slice(1)
});
capitalize('abc')
//输出{}，返回"Abc"
capitalize('abc')
//输出{abc: "Abc"},返回"Abc"
</pre>

#### 2. once
代码：
<pre>
function once (fn) {
  var called = false;
  return function () {
    if (!called) {
      called = true;
      fn.apply(this, arguments);
    }
  }
}
</pre>

官方注释：确保一个函数只被执行一次

理解：once函数接收一个函数，并生成一个Boolean值传给返回的函数，实现对于同一个函数实例，执行一次后，Boolean值改变，则后续调用会忽略。
难点：变量作用域
用例：
<pre>
function test(){console.log('test')}
let m = once(test)
m()
//output:'test'
m()
//output:
let n = once(test)
n()
//output:'test'
//m指向once函数返回的函数实例，n指向另一个实例，互相不能访问对方的作用域
</pre>
