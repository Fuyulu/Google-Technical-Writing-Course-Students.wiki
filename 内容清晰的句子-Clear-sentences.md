*本文译自* [*Google Technical Writing Course*](https://developers.google.cn/tech-writing/one/clear-sentences)

喜剧作家追求最有趣的内容，恐怖作家追求最惊悚的内容，技术作家追求最准确的内容。对于技术写作，内容清晰明确优先于其他一切规则。本单元介绍可以使句子清晰明确的方法。
## 选择有力的动词 Choose strong verbs
许多技术作家相信动词是一个句子最重要的部分。选择了正确的动词，句子剩余的部分自然水到渠成。遗憾的是，一些作者只是复用一小部分温和动词，这就好比每天给客人提供受潮的饼干和焉软的生菜。挑选正确的动词会耗费点时间但是会产生更令人满意的结果。

为了吸引和教育读者，选择准确，有力，具体的动词。减少不准确，无力或者语义宽泛的动词，比如：
* *be* 的变位： is, are, am, was, were等
* occur
* happen

思考如何加强以下句子的弱动词使句子内容更吸引人：

Weak verb | Strong Verb
----------|-----------------
The error **occurs** when clicking the Submit button.| Clicking the Submit button **triggers** the error.
This error message **happens** when...|The system **generates** this error message when...
We **are** very careful to ensure...|We carefully **ensure**…

许多作者依赖 *be* 动词变位就好像是橱柜上仅有的调味品。撒点不一样的动词让你的文章变得更开胃。有时 *be* 动词变位也是一个最佳选择，所以也没必要取消写作中所有 *be* 动词的使用。

注意一些语义宽泛的动词经常预示其他问题，比如：
* 句子中不准确或者缺失的施动者
* 被动语句

### *练习 Exercise*
通过修改动词明确下文句子内容。在此过程中，你可以随意重新排列句子并且新增，修改或者删除单词：
1. When a variable declaration doesn't have a datatype, a compiler error happens.

2. Compiler errors occur when you leave off a semicolon at the end of a statement.

**Rewrite**:

1. When a variable declaration doesn't **specify** a datatype,  a compiler **generates** an error message.
2. Compilers** issue** errors when you **omit** a semicolon at the end of a statement.

## 减少there is/there are
以 **There is** 和 **There are** 开头的句子将一对宽泛的动词和名词凑在了一起。这样平平无奇的结合使读者感到无聊。给你的读者提供一个真正的主语和动词展示你对读者的真爱。

最好的情况下，你可能只是删除 **There is** 或者 **There are** 。思考下文例句：

>There is a variable called `met_trick` that stores the current accuracy.

删除 **There is** 替换为一个更好的主语。下文的例句都比原句更清晰：

>A variable named `met_trick` stores the current accuracy.
> The `met_trick` variable stores the current accuracy.

有时你也可以通过移动真正的主语至句首来修改 **There is** 和 **There are**句子。注意下文句子的代词 **you**出现在句尾：
>There are two disturbing facts about Perl you should know.

将**You** 替换 **There are** 加强了语句内容：
>You should know two disturbing facts about Perl.

依旧在其他一些场景中，作者会以 **There is** 和**There are** 作为句首来避免创建主语和动词的麻烦。如果本来就没有主语，可以考虑创造一个。例如，以下 **There is** 句子没有指明受体：
>There is no guarantee that the updates will be received in sequential order.
用有意义的主语（比如**clients**) 代替 “There is" 会让读者感到语义更明确：
>Clients might not receive the updates in sequential order.

### *练习 Exercise*
通过删除以下句子的**There is** 使其内容更明确，也可以重构，增添，修改或者删除其他单词：
1. There is a lot of overlap between X and Y.
2. There is no creator stack for the main thread.
3. There is a low-level, TensorFlow, Python interface to load a saved model.
4. There is a sharding function named `distribute` that assigns keys.

**Rewrite**:

1. X and Y overlap a lot.
2. The main thread does not provide a creator stack.
3. TensorFlow provides a low-level Python interface to load a saved model.
4. The `distribute` sharding function assigns keys.

## 尽量减少特定形容词和副词的使用 Minimize certain adjectives and adverbs
形容词和副词在科幻小说和诗歌中有有令人惊叹的表现。正是形容词的功劳，使再普通不过的草（plain old grass)变得**野性（prodigal）**和 **青翠（verdant）**，无生命的头发变得**光泽（ lustrous)** 和**旺盛（exuberant）**。副词策马**疯狂（madly）** 而**自由（freely）** 地奔跑，狗 **大声（loudly)** 而 **凶猛（ferociously)** 地吠叫。但是，形容词和副词有时会让读者破口大骂（bark loudly and ferociously）。那是因为形容词和副词对技术文档读者来说往往定义模糊且过于主观。更糟的是，形容词和副词会让技术文档听起来像市场营销材料。思考下文一段技术文档的内容：
>Setting this flag makes the application run screamingly fast.

诚然，**尖叫（screamingly fast）** 吸引了读者的注意，但并不是一个好的方式。为你的技术文档读者提供真实的数据而不是营销口号。将主观的形容词和副词重构成客观的数字信息。例如：
>Setting this flag makes the application run 225-250% faster.

以上的修改是否削减了句子的魅力？是有一点，但是修改后的句子获得了准确性和可信度。


**下一篇：**[短句 Short sentences](https://github.com/Fuyulu/Google-Technical-Writing-Course-Students/wiki/%E7%9F%AD%E5%8F%A5-Short-sentences)
