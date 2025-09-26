# 后端小哥被智能体开发逼疯，我用 LangGraph 搭了个框架，3 小时搞定！

![智能体开发示意图](https://picsum.photos/seed/agent/800/400)

## 引言

上周三下午，后端组的老王顶着两个黑眼圈冲到我工位，手里攥着键盘线跟攥着救命稻草似的：

"兄弟！救个命！老板让我搞个能自己查资料、自己推理的智能体，说要实现什么ReAct模式，我看了三天论文，脑子比我家猫的毛还乱！"

我瞥了眼他屏幕上密密麻麻的公式，心里嘀咕：这不就是让程序自己"思考+动手"吗？但看着老王快哭的表情，作为全公司公认的"工具人之王"，我怎能坐视不管？

"啥需求？"我呷了口可乐。

"就是让程序能像人一样，先分析问题，需要查资料就调用搜索工具，拿到结果再接着分析，直到给出答案。"老王语速比机枪还快，"我试了用函数调用来回嵌套，结果逻辑乱成一团麻，调试的时候差点把显示器砸了！"

我摸着下巴琢磨：这场景怎么有点眼熟？哦对了，前阵子刷到的LangGraph框架不就是干这个的吗？专门处理这种带状态、带循环的工作流。

"给我三小时，"我把可乐罐捏扁，"保你能跑通demo。"

老王眼睛瞪得像铜铃："真的假的？这玩意儿学术界都吵得火热，你三小时能搞定？"

我指了指屏幕上的LangGraph文档："别废话，看好了。"

（偷偷打开手机备忘录：1. 先搞懂ReAct到底是啥 2. 理清LangGraph的节点和边 3. 千万别在老王面前露怯）

## 屌丝逆袭开始

吹出去的牛就是泼出去的水，哪怕硬着头皮也得接住。

其实智能体开发难就难在"思考-行动"的循环逻辑，普通代码写起来容易变成"意大利面条"。但LangGraph这工具天生就是为这事儿设计的——用图结构定义工作流，该循环循环，该分支分支，清爽得很。

下面就跟大家唠唠，我是怎么用它搭出ReAct智能体，顺便在老王面前装了波大神的～

## 一、系统架构设计

![智能体架构图](https://picsum.photos/seed/langgraph/800/400)

我搭的这个智能体框架，说白了就是个"会自己做决策的流程机器人"，核心就三个模块，简单到老王都能看懂：

✅ **思考模块**：靠大语言模型当"大脑"，分析问题、决定下一步动作（是直接回答还是调用工具）

✅ **行动模块**：对接各种工具（比如搜索、数据库查询），执行"大脑"下达的指令

✅ **工作流控制器**：用LangGraph的图结构管理整个流程，什么时候该思考，什么时候该行动，循环到啥时候停，全由它说了算

## 二、核心技术实现

### 1. LangGraph工作流基础

LangGraph最骚的地方在于，它把复杂的智能体逻辑变成了"画流程图"。你只需要定义节点（做什么）和边（怎么走），剩下的交给框架就行。

刚开始我踩了个大坑：把节点函数写得太复杂，结果调试的时候找不着北。后来才明白，节点要像切菜一样越细越好：

```ts
// 定义工作流的核心代码，是不是像画流程图？
const workflow = new StateGraph(MessagesAnnotation, ConfigurationSchema)
  .addNode("callModel", callModel) // 思考节点：让模型分析问题
  .addNode("tools", new ToolNode(TOOLS)) // 行动节点：执行工具调用
  .addEdge("__start__", "callModel") // 开始 -> 先思考
  .addConditionalEdges(
    "callModel",
    routeModelOutput, // 条件判断：思考后该行动还是结束？
  )
  .addEdge("tools", "callModel"); // 行动完了 -> 再思考
```

💡 **踩坑提醒**：刚开始我忘了加`tools`到`callModel`的边，结果智能体调用完工具就罢工了。这就像人做完饭忘了吃一样——流程断了！

### 2. 状态管理：智能体的"记忆"

智能体之所以能连续思考，全靠状态管理。LangGraph的`MessagesAnnotation`就像个记事本，把聊天记录、工具结果全记下来：

```ts
// 处理状态的函数，相当于给智能体装个记忆
async function callModel(
  state: typeof MessagesAnnotation.State, // 当前记忆
  config: RunnableConfig,
): Promise<typeof MessagesAnnotation.Update> { // 新记忆
  const model = (await loadChatModel(configuration.model)).bindTools(TOOLS);
  
  // 把历史记录和新问题一起喂给模型
  const response = await model.invoke([
    { role: "system", content: "你是个会思考的助手..." },
    ...state.messages, // 之前的聊天记录
  ]);
  
  return { messages: [response] }; // 把新思考结果记下来
}
```

✨ **小技巧**：千万别自己手写状态管理！我一开始觉得这玩意儿简单，想自己用数组存消息，结果并发处理的时候乱成一锅粥。用框架自带的状态注解，省心一百倍！

### 3. 条件路由：智能体的"决策力"

最关键的是让智能体知道"什么时候该停，什么时候该继续"。我写了个简单的路由函数，相当于给智能体装了个"决策开关"：

```ts
// 判断下一步该干嘛的函数，像个交通信号灯
function routeModelOutput(state: typeof MessagesAnnotation.State): string {
  const lastMessage = state.messages[state.messages.length - 1];
  // 如果模型说要调用工具，就去行动节点；否则结束
  if ((lastMessage as AIMessage)?.tool_calls?.length || 0 > 0) {
    return "tools"; // 去干活！
  } else {
    return "__end__"; // 可以交差了！
  }
}
```

老王看到这段代码时拍大腿："我之前就是少了这个判断，要么提前结束，要么死循环，差点把服务器跑崩了！"

### 4. 工具系统：智能体的"手脚"

光会思考不行，还得能动手。我给智能体装了个"搜索手脚"，用Tavily查网络信息：

```ts
// 给智能体装个"搜索手"
import { TavilySearchResults } from "@langchain/community/tools/tavily_search";

const searchTavily = new TavilySearchResults({
  maxResults: 3, // 一次最多查3条结果
});

export const TOOLS = [searchTavily]; // 工具列表，以后想加新工具直接塞这里
```

💡 **实战经验**：工具定义一定要写清楚参数和用途！我刚开始没给工具写说明，模型老是瞎调用。后来在工具描述里加了"只能查2023年以后的信息"，准确率立马上去了。

## 三、自定义扩展与骚操作

老王说他们老板可能还想要加数据库查询、文件分析这些功能。我早就留了一手，这框架扩展起来比拼乐高还简单：

1. **加新工具**：直接在`tools.ts`里加新工具实例，比如`const queryDB = new DatabaseTool(...)`，然后丢进TOOLS数组就行

2. **换模型**：配置里改个参数，想用工大讯飞的模型就填`"iflytek/xinghuo"`,想用通义千问就填`"tongyi/qianwen"`，不用改核心逻辑

3. **改思考方式**：换个系统提示模板就行。比如想让智能体更谨慎，就加一句"不确定的话一定要先搜索验证"

```ts
// 改配置比换手机壳还简单
export function ensureConfiguration(config: RunnableConfig) {
  return {
    systemPromptTemplate: configurable.systemPromptTemplate ?? "你是个谨慎的助手...",
    model: configurable.model ?? "tongyi/qianwen", // 换模型只改这里
  };
}
```

老王试了加个本地文件读取工具，居然五分钟就搞定了，笑得褶子都开了："这框架比我家狗还听话！"

## 四、开发调试小技巧

写智能体最烦的就是调试——不知道它卡在哪个环节了。我总结了几个偷懒技巧：

1. **用LangGraph Studio**：这玩意儿能可视化工作流，哪个节点出问题一目了然，还能回退到上一步重跑，比单步调试爽十倍

2. **加详细日志**：在每个节点开头加`console.log("进入callModel节点，当前消息：", state.messages)`，出问题时日志比算命先生还准

3. **先跑小例子**：别一上来就搞复杂逻辑，先跑通"查天气"这种简单场景，再慢慢加功能。我就是先让智能体查"今天北京天气"，跑通了再扩展的

## 五、总结

这次用LangGraph搭ReAct智能体，其实就是把复杂问题拆成了"思考-行动-再思考"的循环，框架帮我们管好了流程，我们只需要专注于"每个步骤该干啥"。

这工具最适合搞那些需要"多轮决策+调用外部资源"的场景，比如智能客服（先理解问题，查用户订单，再回答）、数据分析助手（先明确需求，查数据库，再生成报告）。

最后老王拿着我写的框架，不仅交了差，还被老板夸"技术敏感度高"。他非要请我吃火锅，席间还说："以后我们组的智能体项目，技术负责人非你莫属！"

嘿，本来只想帮个忙，没想到还捞了个跨部门合作的机会，这波不亏～

### 互动时间

你们有没有过"用框架救急"的经历？比如用某个工具快速搞定了看似复杂的需求？评论区分享你的故事，抽1人送【LangChain实战手册】电子书～

🐟️如果你的同事还在手写智能体逻辑，转发这篇文章给他，一起摸鱼划水～🐟️

### 往期推荐

👉 [用LangChain 5分钟搭个PDF问答助手，老板以为我加班到深夜](https://juejin.cn/post/xxx)