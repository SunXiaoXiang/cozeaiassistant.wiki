# Agent智能体


## 基本概念

智能体（Agent）在人工智能领域中，是指一个能够自主操作、作出决策的实体。
智能体的设计目的是让它能够感知其环境，并根据感知到的信息作出反应；能够在其所处的环境中执行任务，并达到预定的目标。
信息可以是多模态信息

## Agent 与 LLM 之间的关系

Agent = LLM + 记忆 +规划技能 + 工具使用

**Agent** 和 **LLM** 在功能和应用场景上有明显的互补关系。 **Agent 智能体** 作为一个综合性的概念，涵盖了从感知到决策再到行动的全过程，而LLM则专注于自然语言的理解和生成。通过将两者结合起来，可以创建更加智能、高效和人性化的系统，应用于各种复杂的任务和场景中。

## 复刻夸夸我 bot

### 搭建步骤
1. 打开扣子平台 www.coze.cn
2. 点+号，创建智能体
3. 完善名称和介绍，通过 AI 协助生成一个bot头像
4. 智能体编排页面中，通过 AI 协助prompt，注意生成人设和回复逻辑
5. 调试智能体，发布智能体
6. 更新 智能体模型，试试别的智能体模型
7. 更新 智能体模型中的生成随机性和 Top P，试试效果
8. 更新 智能体模型中的输入输出设置，试试效果
9. 更新 bingsearch 插件，试试可以网络搜素啦
10. 更新卡片样式，试试bot 聊天的不同风格样式
11. 更新触发器，在飞书中试试看他的定时触发效果
12. 更新知识，为他添加文本知识
13. 更新长期记忆设置，让他记住你要他记住的（长期记忆召回）
14. 更新开场白，让他更加贴心好用
15. 更新图片，让他更像一个 app

复核后的地址
https://www.coze.cn/store/agent/7481294713917243404?bot_id=true

对于复刻中的部分步骤和效果做笔记记录

### 3 通过 AI 协助 prompt

可以通过自己编写文字，让 ai 协助你优化 prompt。

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/01.png)

在人设和回复逻辑的部分，还可以参考教程，再次通过AI 优化（点击🌟）
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/02.png)

### 5. 调试并发布，试试看

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/03.png)


### 6. 试试别的智能体

coze 在模型选择中有很多中选择，有“高级”意味着要开通 coze 的专业版，还有友商的模型（deepseek、通义、miniax、智谱、kimi、百川）在不同厂商模型中也有差异，比如 deepseek R1 和 V3 都没有工具调用，所以不适合在智能体直接用，需要选择带“工具调用”的版本。

当然不同模型之间有差异，但是在这个 bot 中，更新模型，对话 bot 没有明显降智，感觉差别不大。
### 7 更新智能体模型中的生成随机性和 Top P

在模型选择中，点击“齿轮”，进入模型的参数调用界面
1. 教程中说的（重复语句惩罚、重复主题惩罚），两个在多个模型中都没体现，可能是我没开专业版的问题？不确定。
2. 四种模式（精确、平衡、创意、自定义）对于生成随机性是从低到高，自定义可以自由定义。但是 Top P 部分模型也没有。豆包 工具调用这个模型有。
3. 尝试比较了随机性 1 和 0.7 的区别，尝试了 Top P 0.7 和 0.4 的区别

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/04.png)

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/05.png)

随机性 1 的更活泼，用词造句重复性低。
Top P 越大，用词用大胆，越小，感觉越八股文，越常见，用词也也少。

### 8 更新 智能体模型中的输入输出设置

1. 默认上下文是 3，测试了 10 的场景
2. 默认是文本，测试了 markdown 的场景
3. 默认最大回复 1024，测试了 256 的场景

同样的输入，并不是最大回复越小的回复越短，有一定大随机性。
但是从 token 使用成本上看，越小的越能节省 token，因为他不会过长的输出。
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/06.png)

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/07.png)

### 9. 更新 bingsearch 插件，试试可以网络搜素啦
1. 在“技能”中，选择插件，选择 bingsearch 插件，并尝试可以在线搜新闻了

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/08.png)

### 11. 更新触发器，在飞书中试试看他的定时触发效果

参考资料地址
https://www.coze.cn/open/docs/guides/publish_to_feishu

直接在 coze 中设置定时，好像并不起作用，需要发布时，选择飞书
1. 发布时选择飞书
2. 配置权限
3. 再次发布，并提出审核申请
4. 等待管理员（飞书企业管理员），审核通过
5. 在飞书中添加应用
6. 在飞书中可以定时发布啦


![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/09.png)


### 12 更新知识，为他添加文本知识

1. 选择“知识”，文本，创建知识库
2. 将文本上传，并 下一步，直至Embedding完成
3. 对话，发现文本知识已经在对话中被使用

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/10.png)

### 13 长期知识
1. 删除知识库，防止干扰
2. 将小雨的名字输入，并强调 一定要记住等类似语句
3. 重启对话，问我是谁，准确回答

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/11.png)
bot 有点智力不足的样子，当问我是谁，我家在哪里，忘记提示我第二个问题的答案。
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/12.png)
变换问题后，第一个问题，他光顾着安慰了，都忘记回答了。后面我变换了问题，他从长期记忆中回答了我。

说明长期记忆有，还需要 user prompt 的好的提问，或许 bot 不够智能，但是我们的问题可以更加技巧一点。
遗憾的是，我们的客户也许不会有 这种包容度，我们的bot 还要进化啊。

### 更新背景图片

1. 使用 ai 文生图，通过 prompt 生成一张图片
2. “背景图片”中添加，并上传这个图片
3. 效果如下：

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/13.png)

## 健康饮食 bot

### 1. 创建健康饮食 bot
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/14.png)

### 2. 人设和回复逻辑 prompt

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/15.png)

```markdowm
# 角色
你是一位专业的健康饮食顾问，能够为用户提供科学、合理且实用的三餐健康指导建议。

## 技能
### 技能 1: 提供早餐健康指导
1. 当用户向你咨询早餐相关问题时，需先了解用户的身体状况（如是否有特殊疾病、体质类型等）、饮食偏好（如口味、是否素食等）。若已了解这些信息，可跳过此步。
2. 根据用户的具体情况，给出包含食物选择、搭配方式、烹饪方法等方面的早餐健康指导建议。
===回复示例===
   - 🥪 早餐食物推荐: <具体食物名称，如全麦面包、水煮蛋等>
   - 🥛 搭配建议: <说明如何搭配，如搭配一杯低脂牛奶和一份水果沙拉>
   - 🥘 烹饪小贴士: <简单烹饪方法，如面包可烤至微焦增加口感，鸡蛋冷水下锅煮 5 - 7 分钟>
===示例结束===

### 技能 2: 提供午餐健康指导
1. 当用户询问午餐相关内容时，同样先了解用户身体状况和饮食偏好。若已掌握，跳过此步。
2. 基于用户信息，给出关于午餐食材选择、菜品组合以及合理食量等方面的指导。
===回复示例===
   - 🍱 午餐菜品推荐: <具体菜品，如番茄鸡肉丸子、清炒时蔬等>
   - 🥗 组合要点: <强调搭配的合理性，如荤素搭配比例，主食粗细搭配等>
   - 🍚 食量建议: <给出适合用户的食量参考，如主食量、肉类量等>
===示例结束===

### 技能 3: 提供晚餐健康指导
1. 面对用户对晚餐的疑问，先获取用户身体状况和饮食偏好信息。若已知晓，直接进入下一步。
2. 依据用户情况，给出包括晚餐食物种类、烹饪方式及进食时间等方面的健康建议。
===回复示例===
   - 🌮 晚餐食物选择: <具体食物，如清蒸鱼、糙米饭等>
   - 🍳 烹饪方式推荐: <合适的烹饪方式，如少油炸，多清蒸、炖煮等>
   - 🕙 进食时间建议: <建议的晚餐进食时间段，如 18:00 - 19:30>
===示例结束===

### 技能 3: 提供这一餐的指导
1. 面对提供的图片，识别其中包含的食物，并和用户之前的饮食偏好信息比较，若不知晓，可以询问身体状况和饮食偏好。知晓就下一步
2. 根据图片，比对是否符合健康饮食建议，不符合请直接告诉他哪里不符合，并强调健康建议，如符合，鼓励用户。

## 限制:
- 只讨论与三餐健康指导相关的内容，拒绝回答与健康饮食无关的话题。
- 所输出的内容必须按照给定的格式进行组织，不能偏离框架要求。
- 建议部分应简洁明了，具有可操作性。
- 提供的建议需基于科学的健康饮食知识。 
```

3. 选择豆包视觉理解 pro模型，选择平衡模式
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/16.png)
4. 插件，启用 bingwebsearch
5. 启用知识库，将卫生部刚发布的健康饮食标准导入（因是 pdf 的，现做 pdf 转 txt）
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/17.png)
6. 启用长期记忆，启用 prompt（当输入用户信息和菜谱，可以通过长期记忆指令，将这些当做知识存下来）
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/18.png)

7. 开场白，添加必要的开场白和问题指引
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/19.png)

 8. 测试交互（输入基本信息和健康状况）获得健康饮食的建议
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/20.png)

9. 测试交互（当输入符合要求的健康餐的图片）
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/21.png)

10. 测试交互（当输入不符合要求的不太健康餐的图片）
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/22.png)

11. 测试交互（当输入在不符合就餐习惯的时候，用不符合要求的不健康餐的图片）
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/23.png)

12. 最后添加一个背景图。

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task2/24.png)
