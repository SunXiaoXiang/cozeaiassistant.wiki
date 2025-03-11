

# 1 AI工作流
## workflow

工作流（Workflow）是指完成一项任务或目标时，按照特定顺序进行的一系列活动或步骤。

Workflow 有输入、输出、Workflow 中还有分步骤及步骤编排。目的是生成一段可自动化执行的有确定流程的一系列动作步骤。

Agent（智能体）是执行特定领域的 AI 助手。有一些 agent 是没有编排，只依赖于 prompt 和基础大模型的能力完成。

Workflow 更擅长全局性、重复性、业务流程很固定的业务场景。
Agent 更适合 局部的、标准化、可以依赖基础大模型就很好完成的业务场景。

# 2. Coze

扣子（Coze）是AI 应用开发平台，让我们可以使用低代码的方式，将 AI 集成到 Agent 或 应用中，降低我们使用AI 的难度。

Coze 的优势：
1. 火山引擎有白嫖的羊毛资源
2. 支持飞书！！！
3. 丰富的数据源
4. 工作流设计灵活
5. 丰富的插件体系
6. 支持的基模越来也丰富

对我来说，有 1 和 2 就足够了，但是 3-6 确实也越用越爽。

# 3. 自学教程资料

初步看了下 飞行社的 4w 字教程很适合自己，接下来会按照 datawhale 教程和飞行社教程同步学习

# 4. 1分钟快速开始

通过一个例子快速开始了 bot，这个 bot 对话还行，很智能。

## 一点点尝试

完成后，我又重新建立一个
1. 想通过创建的时候就指定男声，是不是就可以不用选“音色设置”了？

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task1/01.png)

2. 结果发现，还可以更智能优化，至少提示词明确要语音，但他还是没设置。
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task1/02.png)

3. 之前的 1 分钟快速，采用原始提示词（已经很棒了），但是这个版本我修改了下，想让他更像 GuRu 的风格。

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task1/03.png)

3. 更新后的提示词如下：
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task1/04.png)

4. 没有更新其他的部分，发布

使用体会，和之前的版本相比，其实差异不大，一样很智能，且因为定义了领域，他在领域中确实很多

下一步优化 prompt 的方向
1. 目前 bot 话太多，他应该引导用户多对话，多用短句，而不是很多长句子。这样对话的人听得多，讲的少。
2. 目前对于中英混合输入的，prompt 想让他告诉用户中英文混合输入的，用英语表达是怎么样的，但目前这部分他没重复，但是他听得懂，且能继续对话。
3. 主动发起的对话太过泛泛，可能和他没联网，没有时事信息相关，总感觉聊八卦吃瓜，能越聊越起劲。
4. 最好能在窗体上加入英文的字幕，这样和听力能一起提升。

https://www.coze.cn/store/agent/7480576575302795327?bot_id=true


资料引用
1. 教程地址：https://www.datawhale.cn/learn/summary/105

