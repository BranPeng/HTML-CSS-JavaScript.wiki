对大多技术人员来说都比较熟悉CSS选择器，举一例子来说，假设给一个p标签增加一个类（class），可是执行后该class中的有些属性并没有起作用。通过Firebug查看，发现没有起作用的属性被覆盖了，这个时候突然意识到了CSS选择器的优先级问题。严格来讲，选择器的种类可以分为三种：标签名选择器、类选择器和ID选择器。而所谓的后代选择器和群组选择器只不过是对前三种选择器的扩展应用。而在标签内写入style=""的方式，应该是CSS的一种引入方式，而不是选择器，因为根本就没有用到选择器。而一般人们将上面这几种方式结合在一起，所以就有了5种或6种选择器了。

最基本的选择器是元素选择器(比如div),ID选择器(比如#header)还有类选择器(比如.tweet)。一些的不常见的选择器包括伪类选择器(:hover)，很多复杂的CSS3和正则选择器，比如：first-child，class ^= “grid-”。CSS选择器具有高效的继承性，引用Steve Souders的话， CSS选择器效率从高到低的排序如下：

* **id选择器（#myid）**
* **类选择器（.myclassname）**
* **标签选择器（div,h1,p）**
* **相邻选择器（h1+p）**
* **子选择器（ul > li）**
* **后代选择器（li a）**
* **通配符选择器（*）**
* **属性选择器（a[rel="external"]）**
* **伪类选择器（a:hover, li:nth-child）**

纵使ID选择器很快、高效，但是它也仅仅如此。从Steve Souders的CSS Test我们可以看出ID选择器和类选择器在速度上的差异很小很小。

在Windows系统上的Firefox 6上，我测得了一个简单类选择器的（reflow figure）重绘速度为10.9ms，而ID选择器为12.5ms，所以事实上ID比类选择器重绘要慢一点点。

ID选择器和类选择器在速度上的差异基本上没有关系。

在一个标签选择器(a)的测试上显示，它比类或ID选择器的速度慢了很多。在一个嵌套很深的后代选择器的测试上，显示数据为440左右！从这里我们可以看出ID/类选择器 和 元素/后代选择器中间的差异较大，但是相互之间的差异较小

### 选择器的优先级是怎么规定的呢？

一般而言，选择器越特殊，它的优先级越高。也就是选择器指向的越准确，它的优先级就越高。通常我们用1表示标签名选择器的优先级，用10表示类选择器的优先级，用100标示ID选择器的优先级。比如上例当中 .polaris span {color:red;}的选择器优先级是 10 + 1 也就是11；而 .polaris 的优先级是10；浏览器自然会显示红色的字。理解了这个道理之后下面的优先级计算自是易如反掌：
```
div.test1 .span var 优先级 1+10 +10 +1  
span#xxx .songs li 优先级1+100 + 10 + 1  
#xxx li 优先级 10
```

对于什么情况下使用什么选择器，用不同选择器的原则是：
 
1、准确的选到要控制的标签；
 
2、使用最合理优先级的选择器；
 
3、HTML和CSS代码尽量简洁美观。通常：
 
①最常用的选择器是类选择器。

②li、td、dd等经常大量连续出现，并且样式相同或者相类似的标签，我们采用类选择器跟标签名选择器结合的后代选择器 .xx li/td/dd {} 的方式选择。

③极少的情况下会用ID选择器，当然很多前端开发人员喜欢header，footer，banner，conntent设置成ID选择器的，因为相同的样式在一个页面里不可能有第二次。

在这里不得不提使用在标签内引入CSS的方式来写CSS，即：
```
<div style="color:red">polaris</div> 
```

这时候的优先级是最高的。我们给它的优先级是1000，这种写法不推荐使用，特别是对新手来说。这也完全违背了内容和显示分离的思想。DIV+CSS的优点也不能再有任何体现。

### 怎么提升CSS选择器性能？

**1、避免使用通用选择器**

```
.content * {color: red;}
```

浏览器匹配文档中所有的元素后分别向上逐级匹配 class 为 content 的元素，直到文档的根节点。因此其匹配开销是非常大的，所以应避免使用关键选择器是通配选择器的情况。

**2、避免使用标签或 class 选择器限制 id 选择器**

```
BAD
button#backButton {…}
BAD
.menu-left#newMenuIcon {…}
GOOD
#backButton {…}
GOOD
#newMenuIcon {…}
```

**3、避免使用标签限制 class 选择器**

```
BAD
treecell.indented {…}
GOOD
.treecell-indented {…}
BEST
.hierarchy-deep {…}
```

**4、避免使用多层标签选择器。使用 class 选择器替换，减少css查找**

```
BAD
treeitem[mailfolder="true"] > treerow > treecell {…}
GOOD
.treecell-mailfolder {…}
```

**5、避免使用子选择器**

```
BAD
treehead treerow treecell {…}
BETTER, BUT STILL BAD 
treehead > treerow > treecell {…}
GOOD
.treecell-header {…}
```

**6、使用继承**

```
BAD 
#bookmarkMenuItem > .menu-left { list-style-image: url(blah) }
GOOD
#bookmarkMenuItem { list-style-image: url(blah) }
```

### 简洁、高效的CSS

所谓高效的CSS就是让浏览器在查找style匹配的元素的时候尽量进行少的查找，下面列出一些我们常见的写CSS犯一些低效错误：

* **不要在ID选择器前使用标签名**

一般写法：DIV#divBox

更好写法：#divBox

解释： 因为ID选择器是唯一的，加上div反而增加不必要的匹配。

* **不要再class选择器前使用标签名**

一般写法：span.red

更好写法：.red

解释：同第一条，但如果你定义了多个.red，而且在不同的元素下是样式不一样，则不能去掉，比如你css文件中定义如下：

1. p.red{color:red;}  
2. span.red{color:#ff00ff}   
如果是这样定义的就不要去掉，去掉后就会混淆，不过建议最好不要这样写

* **尽量少使用层级关系**

一般写法：#divBox p .red{color:red;}

更好写法：.red{..}

* **使用class代替层级关系**

一般写法：#divBox ul li a{display:block;}

更好写法：.block{display:block;}

### 必须记住的30类CSS选择器

大概大家读知道“id”,“class”以及“descendant”选择器，并且整体都在使用它们，那么你正在错误拥有更大级别的灵活性的选择方式。下面提到的大部分选择器都是在CSS3标准下的，所以它们只能在相应最新版本的浏览器中才能生效，你完全应该把这些都记在你聪明的脑袋里面。
 
* *1. * **  
* {
  margin: 0;
  padding: 0;
}
在我们看比较高级的选择器之前，应该认识下这个众所周知的清空选择器。星号呢会将页面上所有每一个元素都选到。许多开发者都用它来清空`margin`和`padding`。当然你在练习的时候使用这个没问题，但是我不建议在生产环境中使用它。它会给浏览器凭添许多不必要的东西。
`*`也可以用来选择某元素的所有子元素。

#container * {
  border: 1px solid black;
}
它会选中`#container`下的所有元素。当然，我还是不建议你去使用它，如果可能的话。

兼容性

* IE6+

* Firefox

* Chrome

* Safari

* Opera

**2. #X**  
#container {
   width: 960px;
   margin: auto;
}
在选择器中使用`#`可以用id来定位某个元素。大家通常都会这么使用，然后使用的时候大家还是得相当小心的。
需要问自己一下：我是不是必须要给这个元素来赋值个id来定位它呢？

`id`选择器是很严格的并且你没办法去复用它。如果可能的话，首先试试用标签名字，HTML5中的新元素，或者是伪类。


兼容性

* IE6+

* Firefox

* Chrome

* Safari

* Opera

**3. .X**  
.error {
  color: red;
}
这是个`class`选择器。它跟`id`选择器不同的是，它可以定位多个元素。当你想对多个元素进行样式修饰的时候就可以使用`class`。当你要对某个特定的元素进行修饰那就是用`id`来定位它。


兼容性

* IE6+

* Firefox

* Chrome

* Safari

* Opera

**4. X Y**  
li a {
  text-decoration: none;
}
下一个常用的就是`descendant`选择器。如果你想更加具体的去定位元素，你可以使用它。例如，假如，你不需要定位所有的`a`元素，而只需要定位`li`标签下的`a`标签？这时候你就需要使用`descendant`选择器了。

专家提示：如果你的选择器像`X Y Z A B.error`这样，那你就错了。时刻都提醒自己，是否真的需要对那么多元素修饰。


兼容性

* IE6+

* Firefox

* Chrome

* Safari

* Opera

**5. X**  
a { color: red; }
ul { margin-left: 0; }
如果你想定位页面上所有的某标签，不是通过`id`或者是&#8217;class&#8217;，这简单，直接使用类型选择器。


兼容性

* IE6+

* Firefox

* Chrome

* Safari

* Opera

**6. X:visited 和 X:link**  
a:link {color:red;}
a:visited {color: purple;}
我们使用`:link`这个伪类来定位所有还没有被访问过的链接。
另外，我们也使用`:visited`来定位所有已经被访问过的链接。


兼容性

* IE7+

* Firefox

* Chrome

* Safari

* Opera

**7. X+Y**  
ul + p {
   color: red;
}
这个叫相邻选择器。它指挥选中指定元素的直接后继元素。上面那个例子就是选中了所有`ul`标签后面的第一段，并将它们的颜色都设置为红色。


兼容性

* IE7+

* Firefox

* Chrome

* Safari

* Opera

**8. X>Y**  
div#container > ul {
  border: 1px solid black;
}
`X Y`和`X > Y`的差别就是后面这个指挥选择它的直接子元素。看下面的例子：

<div id="container">
   <ul>
      <li> List Item
        <ul>
           <li> Child </li>
        </ul>
      </li>
      <li> List Item </li>
      <li> List Item </li>
      <li> List Item </li>
   </ul>
</div>
`#container > ul`只会选中`id`为&#8217;container&#8217;的`div`下的所有直接`ul`元素。它不会定位到如第一个`li`下的`ul`元素。
由于某些原因，使用子节点组合选择器会在性能上有许多的优势。事实上，当在javascript中使用`css`选择器时候是强烈建议这么做的。


兼容性

* IE7+

* Firefox

* Chrome

* Safari

* Opera

**9. X ~ Y**  
ul ~ p {
  color: red;
}
兄弟节点组合选择器跟`X+Y`很相似，然后它又不是那么的严格。`ul + p`选择器只会选择紧挨跟着指定元素的那些元素。而这个选择器，会选择跟在目标元素后面的所有匹配的元素。


兼容性

* IE7+

* Firefox

* Chrome

* Safari

* Opera