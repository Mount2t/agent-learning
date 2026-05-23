#  Open AI接口协议
## 请求参数格式
Http Post请求，JSON格式
```
{    
"model": "Qwen/Qwen3-32B",   
"messages": 
 [      
	  {            
	  "role": "system",            
	  "content": "你是一个专业的电商客服助手，只回答和退货、换货、物流相关的问题。"       
	  },       
	  {            
	  "role": "user",            
	  "content": "买了一周的东西还能退吗？"       
	  }   
],    
 "temperature": 0.1,    
 "max_tokens": 512,    
 "stream": false }
```
messages中有三种角色 
**system（系统角色）**  
模型会始终遵守系统消息中的指令。
**user（用户角色）** 
用户消息就是用户的输入，也就是用户问的问题。
**assistant（助手角色）**
助手消息是模型之前的回答。它的作用是构建多轮对话的上下文。否则模型根本不知道之前的信息。
**注意**
不同的 system 消息会导致完全不同的回答风格

| 参数            | 类型      | 说明                                     | RAG 场景推荐值            |
| ------------- | ------- | -------------------------------------- | -------------------- |
| `temperature` | float   | 控制回答的随机性，0~2 之间。上一篇详细讲过                | 0~0.3                |
| `max_tokens`  | int     | 模型最多生成多少个 Token。超过这个数就会被截断             | 512~2048（根据预期回答长度设置） |
| `top_p`       | float   | 另一种控制随机性的方式，0~1 之间。和 temperature 二选一即可 | 0.7~0.9              |
| `stream`      | boolean | 是否启用流式返回。true 为流式，false 为非流式           | 根据场景选择               |
|               |         |                                        |                      |
`temperature` 和 `top_p` 都是控制随机性的参数，一般只调其中一个就行。本系列统一用 `temperature`，更直观。

##  非流式返回参数格式
```
{    
"id": "chatcmpl-abc123",    
"object": "chat.completion",    
"created": 1700000000,    
"model": "Qwen/Qwen3-32B",    
"choices": [       
{            
	"index": 0,            
	"message": 
	{                
	"role": "assistant",                
	"content": "支持的。根据我们的退货政策，自签收之日起7天内，商品未经使用且不影响二次销售的，您可以申请七天无理由退货。请在订单详情页点击\"申请退货\"按钮，按照提示操作即可。"          
	},            
	"finish_reason": "stop"       
	}   
],    
"usage": 
	{        
	prompt_tokens": 42,        
	"completion_tokens": 68,        
	"total_tokens": 110   
	} 
}
```

## 流式调用
 ### SSE（Server-Sent Events）协议简介
 
 普通的 HTTP 请求是一问一答的模式：客户端发一个请求，服务端返回一个完整的响应，然后连接就关闭了。

SSE 不一样：客户端发出请求后，服务端不会一次性返回所有内容然后关闭连接，而是保持连接打开，持续地往客户端推送数据块。每个数据块是一行文本，以 `data:` 开头。当所有内容都推送完毕后，服务端会发送一个特殊的结束标记 `data: [DONE]`，然后关闭连接。
 ![[Pasted image 20260322165536.png]]
 
流式响应和非流式响应的 JSON 结构有一个关键区别：非流式响应中，模型的回答在 `choices[0].message` 里；流式响应中，每个数据块的增量内容在 `choices[0].delta` 里。 
```
data: {"id":"chatcmpl-abc123","choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]} ​ data: {"id":"chatcmpl-abc123","choices":[{"index":0,"delta":{"content":"可以"},"finish_reason":null}]} ​

data: {"id":"chatcmpl-abc123","choices":[{"index":0,"delta":{"content":"的。"},"finish_reason":null}]} ​ data: {"id":"chatcmpl-abc123","choices":[{"index":0,"delta":{"content":"根据"},"finish_reason":null}]} ​ 

data: {"id":"chatcmpl-abc123","choices":[{"index":0,"delta":{"content":"退货"},"finish_reason":null}]} ​ data: {"id":"chatcmpl-abc123","choices":[{"index":0,"delta":{"content":"政策"},"finish_reason":null}]} ​ 

data: {"id":"chatcmpl-abc123","choices":[{"index":0,"delta":
{},"finish_reason":"stop"}]} ​ 

 data: [DONE]
```