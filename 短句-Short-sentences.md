*本文译自* [*Google Technical Writing Course*](https://developers.google.cn/tech-writing/one/short-sentences)

软件工程师通常会因以下几点控制一个应用的代码行数：
* 较短的代码通常更易读。
* 较短的代码一般比长代码更易维护。
* 额外的代码增加多余的故障点。

事实上，这些规则也能应用在技术写作当中：
* 较短的文档比长文档阅读更快。
* 较短的文档比长文档更易维护。
* 额外的文档内容增加多余的错误点。

追求最短的文档实践需要时间，但最终是值得的。短句不仅比长句沟通更有力，也更易理解。

## 每个句子专注于一个观点 Focus each sentence on a single idea
将每个句子聚焦在一个观点，想法或概念上。就像一个程序的所有语句执行单个任务，句子也应该表达单个想法。例如下面这个长句就包含了多个内容：
>The late 1950s was a key era for programming languages because IBM introduced Fortran in 1957 and John McCarthy introduced Lisp the following year, which gave programmers both an iterative way of solving problems and a recursive way.

以上长句分割成单一观点的短句后得到如下结果：
>The late 1950s was a key era for programming languages. IBM introduced Fortran in 1957. John McCarthy invented Lisp the following year. Consequently, by the late 1950s, programmers could solve problems iteratively or recursively.


### *练习 Exercise*
将下文冗长的句子转化为一系列短句。不要过度修改，仅把单个长句修改为多个。
>In bash, use the if, then, and fi statements to implement a simple conditional branching block in which the if statement evaluates an expression, the then statement introduces a block of statements to run when the if expression is true, and the fi statement marks the end of the conditional branching block.
**Revise**:
>In bash, use the` if`, `then`, and `fi` statements to implement a simple conditional branching block. The `if` statement evaluates an expression. The` then` statement introduces a block of statements to run when the `if` expression is true. The `fi` statement marks the end of the conditional branching block.

## 转化长句为列表 Convert some long sentences to lists
很多时候，极长的句子急需一个列表来拯救。思考下面的句子：
>To alter the usual flow of a loop, you may use either a **break** statement (which hops you out of the current loop) or a **continue** statement (which skips past the remainder of the current iteration of the current loop).

当你在一个长句中看到连词 **or**，就要考虑将其转化为一个列表。当一个长句包含一系列内容项目或任务时，考虑将其重组为一个列表。比如，上文的长句含有连词 **or**，我们可以将其转为如下的列表：

-------------------------------------
To alter the usual flow of a loop, call one of the following statements:
* `break`, which hops you out of the current loop. 
* `continue`, which skips past the remainder of the current iteration of the current loop. 

### *练习 Exercise*
将以下长句重构为简短清晰的句子。确保你的答案包含一个列表：
1. To get started with the Frambus app, you must first find the app at a suitable store, pay for it using a valid credit or debit card, download it, configure it by assigning a value for the Foo variable in the /etc/Frambus file, and then run it by saying the magic word twice.
2. KornShell was invented by David Korn in 1983, then a computer scientist at Bell Labs, as a superset of features, enhancements, and improvements over the Bourne Shell (which it was backwards compatible with), which was invented by Stephen Bourne in 1977 who was also a computer scientist at Bell Labs.

**Rewrite**:
Sentence 1:
Take the following steps to get started with the Frambus app:
1. Find the app at a suitable store.
2. Pay for it using a valid credit or debit card.
3. Download the app.
4. Configure the app by assigning a value for `Foo` variable in the` /etc/Frambus` file.
5. Run the app by saying the magic word twice.

Sentence 2:
The following two Bell Labs computer scientists invented popular shells:
* Stephen Bourne invented the Bourne Shell in 1977.
* David Korn invented KornShell in 1983.
The KornShell is a backwards-compatible superset of the Bourne Shell, containing many improvements over the older shell.

## 删减无关的词 Eliminate or reduce extraneous words
许多句子包含填充词—对读者来说就像文本中的垃圾食品，只占空间却没有营养。例如，观察下面的句子看是否能找到无关的单词：
>An input value greater than 100 causes the triggering of logging.

用简单的**triggers**替换**causethe triggering of** 得到一个更短的句子：
>An input value greater than 100 triggers logging.

加以练习后，你就可以识别冗余的单词并且在删减这些词汇时感到巨大的愉悦。例如，观察下面这个句子：
>This design document provides a detailed description of Project Frambus.

词组**provides a detailed description of**简化为一个动词**describes**(或者 **details**)，得到如下结果：
>This design document describes Project Frambus.


以下表格列出了一些常见的臃肿词组和替换方案：
Wordy	| Concise
------------|---------------------
at this point in time|now
determine the location of|find
is able to|can

### *练习 Exercise*
在不改变原句内容的情况下，简化以下的句子：
1. In spite of the fact that Arnold writes buggy code, he writes error-free documentation.
2. Changing the sentence from passive voice to active voice enhances the clarification of the key points.
3. Determine whether Rikona is able to write code in COBOL.
4. Frambus causes the production of bugs, which will be chronicled in logs by the LogGenerator method.

**Rewrite**:
1. Although Arnold writes buggy code, he writes error-free documentation.
2. Changing passive sentence to active sentence clarifies the key points.
3. Determine whether Rikona can code in COBOL.
4. Frambus causes bugs, which the LogGenerator methods logs.


## 减少从句 Reduce subordinate clauses
从句是一个句子中独立的逻辑片段，包含一个施动者和一个动作。每个句子都包含以下内容：
* 一个主句
* 零或多个附属从句

附属从句修饰主句的观点。正如其名，附属从句的重要性次于主句。例如， 观察以下几个句子：
>Python is an interpreted programming language, which was invented in 1991.
>* main clause: Python is an interpreted programming language
>* subordinate clause: which was invented in 1991

你可以通过引入词辨认出附属从句。以下列表包含常用的从句引入词：
* which
* that
* because
* whose
* until
* unless
* since

一些附属从句前有逗号而有些从句没有。下文中**because**引入的从句前就没有逗号：
>I prefer to code in C++ *because I like strong data typing.*

编辑内容时仔细检查从句。时刻记住`一个句子 = 一个观点` 的准则。从句扩展了主句观点，还是分裂出了新观点？如果是后者，请考虑将从句单独分离成独立的句子。

### *练习 Exercise*
观察下列哪些句子的从句需要被分离为独立句。
1. Python is an interpreted language, which means that the language can execute source code directly.
2. Bash is a modern shell scripting language that takes many of its features from KornShell 88, **which was developed at Bell Labs**.
3. Lisp is a programming language that relies on Polish prefix notation, **which is one of the systems invented by the Polish logician Jan Łukasiewicz**.
4. I don't want to say that Fortran is old, but only radiocarbon dating can determine its true age.

## 区分which 和 that 
**That** 和 **Which** 都引导从句。它们之间的区别是什么？在一些国家，这两个词是可以互相替换的。不可避免的是，留心的美国读者会愤慨地指出你混淆了两个词的使用。

在美国，**which** 通常引导非限制性从句，**that** 引导限制性从句，是句子必不可少的一部分。例如下面这个句子中的主要信息是 **Python is an interpreted language**，去掉**which** 引导的从句也不影响句子内容：
>Python is an interpreted language, **which** Guido van Rossum invented.

作为对比，下面的句子就必须保留**that** 引导的内容。
>Fortran is perfect for mathematical calculations **that** don't involve linear algebra.

如果你大声朗读一个句子，如果在从句前有停顿，使用**which**。如果从句前没有停顿，使用**that**。再回看上面两个句子并大声朗读，你是否听到了停顿？

请在**which**前使用逗号，**that**前不要使用逗号。

**下一篇文章:**[列表和表格 Lists and tables](https://github.com/Fuyulu/Google-Technical-Writing-Course-Students/wiki/%E5%88%97%E8%A1%A8%E5%92%8C%E8%A1%A8%E6%A0%BC-Lists-and-tables)
