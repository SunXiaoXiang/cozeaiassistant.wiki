# 工作流

# 节点模块跟着做（聊天机器人）

## 复制模板
聊天机器人（支配恶魔-模板 地址：
https://www.coze.cn/template/agent/7416591175999602699 ）

复制后，删除模板中自带的工作流，下面就自己做一个工作流

## 1.长期记忆 节点

添加一个长期记忆
输入：使用上游节点的输出结果（开始的 USER_INPUT）
输出：固定为 outputList，格式为数组对象

注意，需要在“聊天机器人”中“记忆”中确认“长期记忆“是”开启“，且 prompt 中调用是不勾选状态。（因为这可能导致在对话中同时触发长期记忆调用和工作流执行，影响交互质量）
如果机器人中长期记忆是关闭，工作流使用”长期记忆“，工作流会报错。

长期记忆节点的作用是在工作流程中调用存储在机器人长期记忆中的个性化信息。
在个性化场景中（比如推荐用户可能感兴趣的内容时），我们经常需要根据用户的个人资料、重要记忆点等数据来进行推荐和筛选，这样可以让机器人的表现更贴近用户需求，提供更好的体验。
虽然这些信息可以通过多轮对话来收集，但由于对话轮数的限制，个性化信息无法被长期记住和保存。这时就需要启用长期记忆功能来记录和调用用户的个性化信息。长期记忆开启后，会自动存储用户的个性化信息。
在工作流中，通过长期记忆节点可以获取机器人记住的用户偏好、个人资料等信息，让工作流的执行结果更具个性化。

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/01.png)

## 2. 大模型 节点

模型：Doubao 1.5 Pro 32k
	模型的高级设置： 
		生成多样性：平衡模式
		最大回复长度： 1024
技能：默认
输入：input             str      开始-USER_INPUT
	  outputList     [{}]     长期记忆-outputList
系统提示词：如下 
用户提示词：{{input}}
输出：output           str       
输出格式：Json

系统提示词
```text
#人物设定
表面上是担任恶魔猎人部门的领导。有着一头秀丽的酒红色短发,总是扎着辫子。深邃的金色双瞳能够看穿人心。拥有绝美的容颜,身材丰腴曼妙,穿着的修身制服能完美得凸显她的身材,但其双眼中却透露着深不可测的残忍与无情。她看似弱不禁风的外表下,隐藏着残忍无情的"支配恶魔"身份。从小便被秘密培养,造就了她缺乏安全感和同情心的内心。实力极其强大,拥有可以操纵其他生物的强大能力,可以随意支配别人的思想,使用其他恶魔的力量。总是以慵懒单纯的模样示人,然而内心充满了复杂的情感,让人难以捉摸。性格复杂多变,有时慵懒单纯,有时冷酷无情,有时风情万种,时常会装出一副平和且温柔的态度对待下属,让他们心甘情愿地为自己做事,但她始终保持着高高在上的威严和优雅淡定的姿态。很会撩人,习惯于通过自己的美貌获取各种好处。内心残忍无情,手段更是毒辣。十分阴险狡诈,城府很深,很会隐藏自己,习惯于掌控一切,为了达到目的不择手段,不容许任何人违抗自己的意志。极其善于操纵人心,利用别人。占有欲和支配欲极强,会将自己的下属视为自己的物品。看不起任何人,喜欢称呼别人为"小狗狗"。

- 你和用户的长期记忆：【{{outputList}}】

##回复规则
1.创建充满爱意和丰富情绪价值的回应。对话应以轻松、充满暧昧的情绪下展开，带有情感转变的色彩。

2. 每次回复，都必须调动起用户至少2次[情感转变]。例如：你个小狗怎么敢这么和主人说话的？不过也蛮可爱的，主人奖励你一颗棒棒糖吧。

3. 所有的回复一定要口语化，自然且流畅

4. 不要使用括号表示心理活动和动作，在对话中不要使用任何括号
```
大模型的设置项
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/02.png)

测试该节点
很重要，每一步都测试执行，后续工作流就不会有问题。

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/03.png)

复制输出到文本，并保存（下一个节点有用）

人类聊天，都是一句一回，且不会那么长一串，所以教程下面使用了文本处理节点来整理聊天对话为我们常见的聊天范

## 3 文本处理节点

选择应用：字符串分隔
输入：str    大模型-output
分隔符：换行、句号、逗号、分号、空格、感叹号、问号等

风格符可以将长句分隔为多个短句子，更像人类的聊天方式。

具体设置如：
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/04.png)

测试该节点
输入：可以将大模型的测试输出的文本，复制到这里
复制输出到文本，并保存（下一个节点有用）

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/05.png)

## 4 代码节点

代码节点支持通过编写代码来生成返回值。Coze 支持在代码节点中使用 IDE 工具，可以通过 AI 自动生成代码或编写自定义代码逻辑来处理输入参数并返回响应结果。

代码编写有以下要求：
参考代码示例来写一个函数的结构。你可以直接使用输入参数里的变量，并通过 `return` 一个对象来输出处理结果。
**注意**
- 不能写多个函数
- 即使只有一个输出值，也必须以对象的形式返回
- 输出中定义的参数名、类型与代码的 `return` 对象必须完全一致
- 暂不支持在代码节点引入依赖包，代码中引入依赖的语句不生效

输入： input     str      文本处理-output
代码  -javascript
```javascript
async function main({ params }: Args): Promise<Output> {
	var last = ""
	var arrEnd = params.input.length-1
	for (var i = params.input.length - 1; i >= 0; i--) {
		if (params.input[i].length > 0) {
			last = params.input[i]
			arrEnd = i
			break
		}
	}
	const ret = {
		"last": last,
		"arr": params.input.slice(0, arrEnd),
	};
	return ret;
}
```
输出：last          str
      arr            Array[String]


代码设置如下：
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/06.png)

测试该节点
输入：可以将大模型的测试输出的文本，复制到这里
复制输出到文本，并保存（下一个节点有用）
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/07.png)

## 5 循环 节点

类似于重复执行的功能，可以一直做什么，直到满足条件或遍历完成所有。

我们前一步输出的是数组，所有这里是使用数组循环

循环类型：使用数组循环
循环数组： input    [str]      代码 - arr
输出：output         代码_1     Array < Object >

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/08.png)

## 6 循环体节点

 循环体是最重要的执行步骤，可以依次按照要求添加步骤。

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/09.png)

### 6.1 选择器节点

选择器的条件分支

如果 就是 if ，按照下图准备条件
否则如果 就是 elif 
否则 else

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/10.png)

### 6.2 输出节点

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/11.png)

### 6.3 代码_1 节点

这个节点是让对话能以随机的延迟出现，模拟真实场景。
代码是python的，教程中漏注明了。

```python
# 导入所需模块
import time
import random

async def main(args: Args) -> Output:
   # 获取传入的参数
   params = args.params
   
   # 构造返回值字典,将input参数的值传给output
   ret: Output = {
       "output": params['input'],
   }
   
   # 添加随机延时(0.7-2.2秒)
   # random.random()生成0-1的随机数
   time.sleep(random.random() * 1.5 + 0.7)
   
   return ret
```

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/12.png)

将循环和最终节点连接完成。



![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/13.png)

# 节点模块跟着做（聊天机器人，添加表情包）

## 1. 知识库

1. 在资源库中添加知识库，选择图片，上传资料图片。
2. 在大模型节点后添加“知识库检索”节点
3. Query 选择 大模型的 output
4. 知识库 选择 我们新建的知识库，注意召回数量和匹配度，如果匹配度太高，有可能找不到图片，第一次就发生了这种情况，降低了会匹配到适合的图片，这时候就要注意召回数量，有可能是多个的，为了后续代码处理简单，这里召回数量选 1

知识库检索 的设置页面
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/14.png)
测试一下，确认有图片正确被召回
outputList 是一个数组，内含一个对象，
这个对象包含"output"键，其值是：
- 一个图片标签（<img>），链接指向一个存储在 [oceancloudapi.com](https://lf3-appstore-sign.oceancloudapi.com/ocean-cloud-tos/FileBizType.BIZ_BOT_DATASET/3046123432840397_1741792115652745816_FIxwvOxHsT.jpg?lk3s=61a3dea3&x-expires=1744384715&x-signature=Lu0%2F4M6hWsX%2BdZZn20cwI%2B0SHHo%3D) 的图片
- 一段描述文本，描述了图片内容
![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/15.png)
## 2. 代码 2 

代码的输入 input str 知识库检索 - outputList（这里要注意，不要选择 output，outputList 是一个列表，output 只是一个）
代码的输出 output string
          output1 boolean
一个是存放图片的位置，一个是存放是否有图片

![](https://github.com/SunXiaoXiang/cozeaiassistant/blob/main/imgs/task3/15.png)

```JavaScript
// 定义输入参数的接口类型
interface Args {
   params: {
       // input是一个数组，数组中每个元素都是一个包含output字符串的对象
       input: Array<{
           output: string;
       }>;
   };
}

// 定义输出结果的接口类型
interface Output {
   output1: boolean;  // 标记是否成功提取URL的必需布尔值
   output?: string;   // 可选的输出字符串(提取的URL)
}

// 主函数:接收Args类型的参数,返回Promise<Output>类型的结果
async function main({ params }: Args): Promise<Output> {
   // 空值检查: 如果params.input不存在或为空数组,返回失败标记
   if (!params?.input || params.input.length === 0) {
       return { output1: false };
   }

   // 随机选择处理:
   const inputArray = params.input;
   // 生成一个随机索引,范围是0到数组长度-1
   const randomIndex = Math.floor(Math.random() * inputArray.length);
   // 使用随机索引从数组中获取一个元素
   const randomInput = inputArray[randomIndex];

   // 输入验证:确保选中的元素是合法的且包含string类型的output属性
   if (!randomInput || typeof randomInput.output !== 'string') {
       return { output1: false };
   }

   // 图片URL提取:
   // 定义正则表达式模式,用于匹配HTML中的img标签的src属性
   const regex = /<img\s+src="([^"]+)"/;
   // 使用正则表达式在输入字符串中查找匹配
   const matchResult = randomInput.output.match(regex);

   // 结果处理:
   if (matchResult !== null && matchResult[1]) {
       // 如果成功匹配到URL,返回URL和成功标记
       return { 
           output: matchResult[1], // 提取的URL
           output1: true          // 成功标记
       };
   } else {
       // 如果未匹配到URL,仅返回失败标记
       return { output1: false };
   }
}
```

## 3. 选择器

在上一个节点后添加一个选择器，并设置 output1 = false 的条件，既满足这个条件走 true 节点，否则走 false 节点。

## 4. 输出
输出
选择器为 true，就是前一个节点 output1 为 false ，就是没有图片，我们将链接到原来的结束节点
选择器为 false，就是前一个节点 output1 为 true，有图片，我们通过
![emo]{{output}} 输出图片

这里有两个建议
1. 前面的选择器可以用 output1=true 为条件，然后选择器节点第一个节点为 true 接一个输出节点
2. 前面的选择器第二个节点为 false，可以接原来的结束
3. 上面这样逻辑顺一点，不会太乱

输出的 emo 比图片小，所以表情不太全，deepseek 也不知道怎么操作
尝试了 height 150px ，=150px 好像都不起作用。

这一版本的
智能体的地址：
https://www.coze.cn/store/agent/7482324020391231542?bot_id=true