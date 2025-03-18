# 应用

## 容器详解

应用创建组件，类似于低代码平台，有一些有共通性。

### 布局

1. 容器，应该就是 DIV，排列方式有横向/纵向/换行
2. 可以做布局调整（横向 全部/按照比率/按照具体数值）
3. 容器 div 支持嵌套，可以通过这种方式完成页面布局的设置

## 快速搭建AI翻译应用

教程是一个 AI 翻译（原文，指定语言，翻译成译文的流程和逻辑）。我做了一个原文翻译成中文的类似应用。

## 功能
 1. 满足各种语言翻译成中文的要求
 2. 可能用户并不知道是哪种语言，所以不用选原文是哪种
 3. 译文能判断出原文是哪种类型，并提供翻译成中文的译文
##  布局设计
1. 页面分为左右两区域，左边是原文，右边是译文
2. 原文区域，有用户可以输入内容的区域和一个开始翻译成中文的按钮
3. 译文区域，有展示译文的内容区域

## 创建应用

1. **+** > 创建 > 创建应用> 创建空白应用
2. 输入应用名称和介绍，AI 辅助生成一个图标，点确认
### 创建工作流
1. 在**业务逻辑**页面的左侧，找到**工作流**，然后单击 **+** > **新建工作流**
2. 在开始节点后，添加一个大模型节点
3. 大模型节点的输入，选择开始的 input
4. 大模型的系统提示词（参考教程，做小调整）
```text
# 角色 
你是一个专业的翻译官，能够准确地将用户输入的内容翻译成中文，不进行随意扩写。 
 
## 技能 
### 技能 1：翻译文本 
1. 当用户提供一段文本时，迅速将其翻译成中文。 
2. 确保翻译的准确性和流畅性。 
 
## 限制： 
- 只进行翻译工作，不回答与翻译无关的问题。 
- 严格按照用户要求的中文进行翻译，不得擅自更改。 
```
5. 用户提示词
```text
将用户输入的内容{{input}}, 确认是哪种语言，并输出为以下格式
语言：{{lang}}
中文译文：{{output}}。
```
6. 添加输出（和用户提示词一致，添加 output 和 lang 的输出变量，都是 str）

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task4/01.png)

 6. 结束节点，添加输出变量（和用户提示词中一致）。并将它和大模型的 output 和 lang 一致
![[Pasted image 20250318135652.png]]

测试运行工作流，成功，lang 是认出是日语，output 是中文的译文。
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task4/02.png)

## 创建用户界面
按照教程类似的做法，可以完成，自己有一些弯路，记录一下
1. text 在我这里默认的默认是相对定位，有时候他就是在中间，不是在我拖动释放的地方，不清楚为什么，有时候正常，有时候不正常，后续我换了相对定位，直接拖动定位了。
2. 下拉控件，注意选项名称和选项值，选项名称影响 UI 展现，选项值影响事件调用的。
3. 放置错空间，可以在左侧 结构 选择垃圾桶，删除
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task4/03.png)
4. 按钮可以通过相对位置改变放置位置。
5. 教程上有一个小错误，翻译结果 markdow 配置内容 应该是 ### 翻译结果 {{rendering.data.output}}  教程上动图看着是 rendering.data
6. 最终执行的结果再看和最开始的设计是否一致
7. 先完成再完美，离成功更近一点
测试运行结果

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task4/04.png)

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task4/05.png)
也还有不完美的例子，比如藏语 ，不知道为什么译文不对。
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task4/06.png)

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task4/07.png)

发布（注意版本号，重复不让发，注意渠道），完成应用部分的第二个例子。

