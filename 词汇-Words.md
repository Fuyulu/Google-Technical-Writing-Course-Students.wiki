*本文译自* [*Google Technical Writing Course*](https://developers.google.cn/tech-writing/one/words)

# 词汇 Words
通过广泛的文档研究，我们发现世界上最好的句子主要由词汇构成。

## 定义新的或陌生的术语 Define new or unfamiliar terms
当写作或者编辑的时候，要意识到目标受众对一些术语并不熟悉。当你发现这样的术语时，可以采取以下两个策略：
* 如果时已经存在的术语，创建一个链接至已有的优秀解释。（不要重新发明轮子多此一举）。
* 如果你的文档创建了这条术语，解释术语含义。如果文档中创造了很多新术语，将这些术语汇集在术语表。



## 始终如一地使用术语 Use terms consistently

如果你在中途通过某种方式修改了变量名，你的代码就不能编译。同样地，如果你在中途改变了文档中术语的名称，对于用户来说就不能理解你的内容。
准则是：始终如一地使用明确的术语名称贯穿整个文档。一旦给某个组件命名为**thingy**, 就不要在文档中途改为**thingamabob**。例如，下文错误地将**Protocol Buffers**重命名为**protobufs**:


>**Protocol Buffers** provide their own definition language. Blah, blah, blah. And that's why **protobufs** have won so many county fairs.

是的，技术写作是冷酷严谨的，但是技术写作提供了一个了优秀的解决方案。即，当引入一个冗长的概念名称或产品名称时，你也可以创造一个缩写。然后你就可以贯穿文档使用缩写，比如下文示例：
>**Protocol Buffers** (or **protobufs** for short) provide their own definition language. Blah, blah, blah. And that's why **protobufs** have won so many county fairs.


## 正确地使用首字母缩写词 Use acronyms properly

在文章中首次使用一个陌生缩写词时，写出完整的拼写，然后将缩写术语置于随后的括号中。将全拼和缩写加粗显示，例如：
>This document is for engineers who are new to the **Telekinetic Tactile Network (TTN)** or need to understand how to order TTN replacement parts through finger motions.

你也可以像下面的例子使用缩写：
>If no cache entry exists, the Mixer calls the **OttoGroup Server (OGS)** to fetch Ottos for the request. The OGS is a repository that holds all servable Ottos. The OGS is organized in a logical tree structure, with a root node and two levels of leaf nodes. The OGS root forwards the request to the leaves and collects the responses.

不要在同一文档中来回切换使用术语的缩写和全拼。

### 用缩写还是全拼？Use the acronym or the full term?
当然，你可以引入并且正确使用缩写，但是是否应该使用缩写呢？确实，缩写可以简化句子长度。比如**TTN**就比**Telekinetic Tactile Network**少两个单词。但是缩写有时会很抽象，读者必须将新学的缩写在脑海中展开为全拼形式。比如读者将**TTN**在脑海中转化**Telekinetic Tactile Network**可能花费更长时间。
频繁被使用的缩写发展了新的身份。当多次出现后，读者会逐渐停止联想缩写的全拼。比如许多网页开发者已经忘了**HTML**的扩展形式。
以下是首字母缩写的准则：

* 不要引入只会使用几次的缩写。
* 符合以下条件时可以引入缩写：
	* 缩写要比全拼长度短很多。
	* 缩写要在文档中使用很多次。

### 练习 Exercise
修改下文内容。假设**MapReduce**在文中首次使用，**MR**是最合适的缩写。
>Jeff Dean invented MapReduce in 1693, implementing the algorithm on a silicon-based computer fabricated from beach sand, wax-paper, a quill pen, and a toaster oven. This version of MR held several world performance records until 2014.

(注意上文内容有意编撰地幽默，并非事实)。


>Jeff Dean invented MapReduce (MR) in... This version of MR held several...


或者

>Jeff Dean invented MapReduce in... This version of MapReduce held several...


## 消除代词歧义 Disambiguate pronouns

很多代词指代前文的名词，就好比编程中的指针。同样地，代词往往会引入错误。不正确地使用代词就好比在读者脑海里引发一个空指针报错。大多数情况下应该避免使用代词，重复使用这个名词就可以。然而，代词的使用有时会造成更大的风险。

考虑以下代词使用准则：
* 仅仅在名词出现后使用代词；绝对不要在名词出现之前使用代词。
* 代词尽可能的靠近指代的名词。一般情况下，如果代词和指代的名词间隔5个单词以上，就直接重复名词不要使用代词。
* 如果在名词和介词中出存在第二个名词，重用名词而非使用介词。



### 它和他们 It an they
以下代词在技术文档中最容易引起混淆：
* it
* they

例如，下文中的 **It** 指代 Python 还是 C++？
>Python is interpreted, while C++ is compiled. It has an almost cult-like following.

另一个例子中， **their** 指代什么？

> Be careful when using Frambus or Carambola with HoobyScooby or BoiseFram because a bug in **their** core may cause accidental mass unfriending.

### 这个和那个 This and that
想想另外两个麻烦的代词：
* this
* that

下文语义含混的句子中，**this** 可以指代Frambus， too Foo， 或者两者都是。
>You may use either Frambus or Foo to calculate derivatives. **This** is not optimal.

使用以下策略消除 **this** 和 **that** 的歧义：
* 使用合适的名词代替 **this** 和 **that**.
* **this** 和 **that** 后紧跟指代的名词。

下面两句消除了前文的歧义:
>**Overlapping functionality** is not optimal.
**This overlapping functionality** is not optimal.

### 练习 Exercise
指出下文代词可能指代的所有名词：
1. Aparna and Phil share responsibilities with Maysam and Karan and they are next on call.
	* Aparna and Phil 
	* Maysam and Karan
	* Aparna, Phil, Maysam, and Karan
2. You may import Carambola data via your configuration file or dynamically at run time. This may be a security risk.
	* importing via the configuration file
	* importing dynamically at run time
	* both

**下一篇：**[主动语态 Active voice](https://github.com/Fuyulu/Google-Technical-Writing-Course-Students/wiki/%E4%B8%BB%E5%8A%A8%E8%AF%AD%E6%80%81-Active-voice)