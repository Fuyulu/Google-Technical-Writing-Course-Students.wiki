*本文译自* [*Google Technical Writing Course*](https://developers.google.cn/tech-writing/one/punctuation)

本节内容对标点符号进行一个快速回顾。

## 逗号 Commas
编程语言对标点符号有明确的规则。与之对比，英语对逗号的要求就很模糊。作为一个准则，在句子中读者会自然停顿的位置插入逗号。在声乐倾向方面，如果句号是一个完整的休止符，那么逗号就可能是一个半音符或四分休止符。换句话说，在逗号处的停顿要小于句号处的停顿。比如，在你大声阅读下面这个句子时，你可能会在 *just* 之前短暂的停顿：

>C behaves as a mid-level language, *just* a couple of steps up in abstraction from assembly language.

一些情况下需要逗号。比如分隔如下嵌入式列表的项目内容：
>Our company uses C++, Python, Java, and JavaScript.

你可能在想一个列表最后的的逗号，在第N-1和N项间的逗号。这种逗号被叫做连续逗号或者牛津式逗号，是有争议的。我们建议将嵌入式列表转化为项目列表来规避争议。

在表达条件的句子中，在条件和结果间使用逗号。比如以下两个句子将逗号用在了正确的位置：
>If the program runs slowly, try the `--perf` flag.
>If the program runs slowly, then try the` --perf` flag.

你也可以在一对逗号间插入一段主题外内容，就像下面这句：
>Python, an easy-to-use language, has gained significant momentum in recent years.

最后，避免用逗号连接两个独立的句子。比如下面的句子：
>Samantha is a wonderful coder, she writes abundant tests.

使用句号断开两个独立的句子，如下所示：
>Samantha is a wonderful coder. She writes abundant tests.

## 分号 Semicolons
句号断开不同主题的句子；分号组织紧密相关的句子。注意下面的句子中的分号使用：
>Rerun Frambus after updating your configuration file; don't rerun Frambus after updating existing source code.

分号前后的句子必须语法完整。如下示例的句子中分号使用是错误的，因为分号后面不是一个完整的句子：
>Rerun Frambus after updating your configuration file; not after updating existing source code.

大部分情况下使用逗号而不是分号来分隔列表项。例如，以下的分号是用是错误的：
>Style guides are bigger than the moon; more essential than oxygen; and completely inscrutable.

许多句子在一个分号后紧跟一个过渡词或者词组。这种情况下，在过渡词后面使用逗号。注意以下句子的逗号使用：
>Frambus provides no official open source package for string manipulation; however, subsets of string manipulation packages are available from other open source projects.

>Even seemingly trivial code changes can cause bugs; therefore, write abundant unit tests.

## 长横杠 Em-Dashes
长横杠是引人注意的标点，有丰富的可能性。一个长横杠代表比一个逗号更长的间隔和停顿。如果逗号是四分音符休止符，那么长横杠就是半音符休止符。例如：
>C++ is a rich language—one requiring extensive experience to master.

作者经常使用一对长横杠来隔开一段题外内容，如下面的句子：
>Protocol Buffers—often nicknamed protobufs—encode structured data in an efficient yet extensible format.

上文可以用逗号代替横杠吗?答案是可以的。那为什么选择长横杠而不是逗号？感觉。艺术。经验。记住—英文的标点是具有延展性的。

## 括号 Parentheses
使用括号来表示次要观点和题外话。括号提示读者所附的文字并不重要。所以一些编辑认为括号内的内容不值得留在文档中。作为妥协，在技术文档中尽可能减少使用括号。

关于句号和括号的规则不总是清晰。以下是一些标准规则：
* 如果括号内是完整的句子，句号放在闭合括号内。
* 如果括号内是不完整的句子，句号放在闭合括号外。

例如：
>(Incidentally, Protocol Buffers make great birthday gifts.)
Binary mode relies on the more compact native form (described later in this document).

