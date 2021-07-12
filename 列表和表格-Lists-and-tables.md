*本文译自* [*Google Technical Writing Course*](https://developers.google.cn/tech-writing/one/lists-and-tables)

好的列表可以将混沌的技术信息整理有序。技术文档读者一般喜欢列表。因此，在写作时尽可能将散乱的内容转化为列表。

## 选择正确的列表 Choose the correct type of list
技术写作中主要有以下三种列表类型：
* 无序列表（符号列表）
* 有序列表（编号列表）
* 嵌入式列表

对没有顺序要求的内容使用无序列表；对有顺序要求的内容使用有序列表。换句话说：
* 对于无序列表，重新排列项目不影响列表内容。
* 对于有序列表，重新排列项目会改变列表含义。

例如，下面的内容采用了无序列表是因为即使改变其排列顺序也不影响列表含义：
>Bash provides the following string manipulation mechanisms:
>* deleting a substring from the start of a string
>* reading an entire file into one string variable

相反，下面的内容采用了有序列表因为修改内容顺序会改变列表含义：
>Take the following steps to reconfigure the server:
>1. Stop the server.
>2. Edit the configuration file.
>3. Restart the server.

嵌入式列表的项目嵌入在句子中。例如，下面这个句子包含四项内容的列表：
>The llamacatcher API enables callers to create and query llamas, analyze alpacas, delete vicugnas, and track dromedaries.

一般来说，以嵌入式列表呈现技术信息是一个很差的方法。尝试将嵌入式列表转化为有序或无序列表。例如，你应该将上文的嵌入式列表修改为如下列表：
>The llamacatcher API enables callers to do the following:
* Create and query llamas.
* Analyze alpacas.
* Delete vicugnas.
* Track dromedaries.

### *练习 Exercise*
将下面的段落转化为一个或多个列表：
>Today at work, I have to code three unit tests, write a design document, and review Janet's latest document. After work, I have to wash my car without using any water and then dry it without using any towels.

**Rewrite:**
>I must do the following at work today:
>* Code three units tests.
>* Rewrite a design document.
>* Review Janet's latest document.
>After work, I must do the following:
>* Wash my car without any water.
>* Dry my car without any towels.

## 保持列表项平行 Keep list items parallel
是什么划分出有效列表和缺陷列表？有效列表是平行的；缺陷列表是非平行的。所有项目罗列在一个平行结构看起来*属于*一个整体。即，一个平行列表的项目匹配以下参数：
* 语法
* 逻辑归类
* 大小写
* 标点符号

与其相反，非平行列表至少有一项未能通过上述的一致性检查项目。

例如，以下列表是一个平行列表是因为所有项目是复数（语法上），可食用的（逻辑归类），小写（大小写），没有逗号或句号（标点符号）。
* carrots
* potatoes
* cabbages

与其对比，以下列表在四项检查参数上都不属于平行结构：
* carrots
* potatoes
* The summer light obscures all memories of winter.

以下列表也是平行的是因为所有的项目都是整句，全部都采用句段式大写和完整的标点。
* Carrots contain lots of Vitamin A.
* Potatoes taste delicious.
* Cabbages provide oodles of Vitamin K.

列表中第一个项目奠定了读者期望的随后项目是什么样式。

### *练习 Exercise*
下面的列表是平行还是非平行结构？
* Broccoli inspires feelings of love or hate.
* Potatoes taste delicious.
* Cabbages.
答案是非平行结构，前两项是整句而第三项不是。

### *练习 Exercise*
以下列表是平行还是非平行结构？
* The red dots represent sick trees.
* Immature trees are represented by the blue dots.
* The green dots represent healthy trees.

答案是非平行结构，第一三项是主动语态，而第二项是被动语态。

## 以祈使动词开始有序列表项 Start numbered list items with imperative verbs
考虑以祈使动词开始有序列表项。**祈使动词**就是一个命令，比如**打开**或者**开始**。例如，注意以下平行列表是如何以祈使动词开头的：
1. Download the Frambus app from Google Play or iTunes.
2. Configure the Frambus app's settings.
3. Start the Frambus app.

以下的有序列表是非平行结构，因为其中两项以祈使动词开始开头，而有一项不是祈使动词开头：
1. Instantiate the Froobus class.
2. Invoke the Froobus.Salmonella() method.
3. The process stalls.

### *练习 Exercise**
修改以下句子为平行结构。保证每个列表项以祈使动词开头：
1. Stop Frambus
2. The key configuration file is /etc/frambus. Open this file with an ASCII text editor.
3. In this file, you will see a parameter named Carambola, which is currently set to the default value (32). Change this value to 64.
4. When you are finished setting this parameter, save and close the configuration file
5. now, start Frambus again.

**Rewrite:**
1. Stop Frambus.
2. Open key configuration file `/etc/frambus` with an ASCII text editor.
3. Change the Carambola parameter from its default value (32) to 64.
4. Save and close the configuration file.
5. Restart Frambus.

## 使用合适的标点 Punctuate items appropriately
如果列表项是句子，使用句段式大小写和标点。反之亦然。例如，以下列表项是句子，因此我们将 **Most** 首字母**M** 大写，而且以句号结束句子：
* Most carambolas have five ridges.

然而，以下列表项不是一个句子，因此首字母 **t** 使用小写，也没有使用句号结尾：
* the color of lemons

## 创建有用的列表 Create useful tables
分析型思维更喜欢表格。给出一页内容包含多个段落和一个表格，工程师的目光会集中在表格上。

创建表格时要考虑以下几个准则：
* 给每列内容创建一个有意义的标题。不要让读者猜测这列内容是什么。
* 避免单个单元格中放置过多文本内容。如果一个单元格放置了两个以上的句子，想想是否应该采用表格以外的形式处理内容。
* 尽管不同列可以容纳不同类型数据，还是要追求单列内容的平行结构。比如，特定表格列的单元格不应该将数字数据和马戏团大象混在一起。

## 介绍每个列表和表格 Introduce each list and table
我们建议用一句话介绍表格和列表告诉读者所呈现的内容。换句话说，给列表和表格一个背景介绍。介绍语句后以冒号而不是句号结尾。
尽管不是一个硬性规定，我们建议把**以下（following)** 这个词放入介绍性语句中。例如，观察以下介绍语句：
>The following list identifies key performance parameters:
Take the following steps to install the Frambus package:
The following table summarizes our product's features against our key competitors' features:

### *练习 Exercise*
给以下表格写一段介绍性句子：
Languages|	Inventor	|Year Introduced|	Key Feature
------------------|---------------|---------------------------|--------------------------------
Lisp|	John McCarthy	|1958	|recursion
C++ |	Bjarne Stroustrup|	1979	|OOP
Python	|Guido van Rossum	|1994	|simplicity

The following table identifies the inventor, year of invention, and key feature of three popular programming languages:

**下一篇：**[段落 Paragraphs](https://github.com/Fuyulu/Google-Technical-Writing-Course-Students/wiki/%E6%AE%B5%E8%90%BD-Paragraphs)