Almost everyday new libraries, frameworks and tools are being released by the developer community, many of which reinvent the wheel.

This is called the ‘Yet Another Framework Syndrome’ (YAFS), or in more general terms ‘Not Invented Here’ (NIH). Whilst innovation is something we should all welcome, YAFS can lead to confusion and frustration for users because there’s a big risk of it introducing more noise than value.

So why develop a new framework while there are so many Java application frameworks out there? 

Answers:<br>
* Because its fun (see [Dutch article](http://www.sdn.nl/SDN/Artikelen/tabid/58/view/View/ArticleID/524/Just-because-its-fun.aspx))
* The journey of developing yet another framework has thought me more than I could have learned implementing an existing framework. Specifically on how other frameworks solved issues that I run into.
* I love the thoughts behind the [Naked Objects Framework]( http://nakedobjects.codeplex.com/) (for dotnet) and the [Apache Isis Framework]( http://isis.apache.org/) (for Java). But looking at the Apache Isis Framework, there are several things I personally dislike which I tried to do better in the Introspect framework. Note that what I dislike does not mean I thinks is wrong in all cases!
 * The domain objects and service objects and repository objects usually extend a convienence class that contains methods to interact with the framework. Extending such a class is not mandatory, because you can implement these methods in your objects, but to me this ignores the principle of "Naked objects" or [POJO’s]( http://en.wikipedia.org/wiki/Plain_Old_Java_Object) .
 * Apache Isis’s uses (depends on) Maven. Maven has its pros (managing dependancies, and standardizing the build process), but is also famous for its cons (difficult to configure, steep learning curve, etc, etc).
 * I personally dislike the way Apache Isis edit’s objects. It wrongly assumes that modified objects need to be persisted after a user has edited a domain object. TODO….


[Home](https://github.com/ntenhoeve/Introspect-Framework/wiki)