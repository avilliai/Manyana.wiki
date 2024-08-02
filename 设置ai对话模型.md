模型相关信息如下<br>
# 需要反复强调的部分
你自己用 设定#模型名 指令的优先级高于你在配置文件填写的模型，所以不要再问“为什么我修改了配置文件模型还是没反应”的问题了。

**一旦你用了 设定#模型名 的指令，配置文件设置的模型将不再对你生效。**<br>
为了避免还是有人看不懂，我再说明白一点：<br>设定#模型名 设置的模型只对设定者个人生效；<br>而配置文件中设置的模型，是对所有人(除了用过 设定#模型名 的人)生效的

`如果你还是看不懂上面说的是什么意思，那就记住不要用 设定#模型名 这样的指令。`
# 下面是配置文件设置模型的相关内容

| 模型(settings.yaml中的model设置)    | 介绍                                                                                                                                   | 配置项(api.yaml对应)             | 评价                                               |
|-------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|---------------------------|--------------------------------------------------|
| characterglm                  | 智谱的超拟人大模型，在这里[申请](https://open.bigmodel.cn/)                                                                                         | chatGLM                  | 付费api，群少/自用可选择                             |
| 讯飞星火                  | 讯飞星火的模型，免费[申请](https://console.xfyun.cn/services/cbm) ，教程详见下方【讯飞星火配置方式】                                                                                        | sparkAI下属的appkey和appsecret                 | lite版免费，响应快，无代理首选                            |
| 文心一言                  | 文心的模型，免费，配置详见下方【文心模型配置方式】                                                                                         | wenxinAI下属的appkey和appsecret                 | 免费，响应快，无代理可选                            |
| Gemini                        | 谷歌Gemini，在这里[申请apikey](https://ai.google.dev/tutorials/setup?hl=zh-cn)，需配置proxy或[GeminiRevProxy](https://github.com/avilliai/Manyana/issues/17)                                                      | gemini<br>proxy或[GeminiRevProxy](https://github.com/avilliai/Manyana/issues/17)              | 免费，稳定,推荐                                     |
| 腾讯元器                 | QQ智能体同款模型，[教程](https://github.com/avilliai/Manyana/issues/31)                                                                                        | 腾讯元器下属的 智能体id 和 token                 | 送1e的限额，应该够用好久了                            |
| random | 免费，免费模型均收集自网络，不保证稳定性。配置random&PriorityModel以调整优先级                                                                                                                 | 【无需配置】                    | 免费，无需代理，全局代理模式下无法使用，学着用规则代理/pac吧哥                               |
| gpt3.5                        | 官方gpt3.5，你也可以使用自己的中转。                                                                                                                | openaiSettings下属的openai-keys和openai-transit      | 你知道自己在干啥就行。不用中转的话，需要配置proxy                              |
| Cozi                          | (注意，coze方案当前已被弃用)GPT4，基于[coze-discord](https://github.com/deanxv/coze-discord-proxy)，教程请查看[Here](https://github.com/avilliai/Manyana/issues/4)，最好配置代理 | cozi<br>proxy(建议)         | 不推荐。很麻烦，并且相关支持将在未来的版本中移除。<br>需要discord小号，每个账号每天都有次数限制(gpt4 100次/天)，可配置多个小号 |

## 文心模型配置方式
[参照](https://cloud.baidu.com/doc/WENXINWORKSHOP/s/Slkkydake#%E8%AF%A6%E6%83%85) 创建应用，并保存apikey和apiSecret，填入api.yaml中wenxinAI部分<br>
(如果你没有实名认证，需要先实名一下)<br>
[开通对应模型](https://console.bce.baidu.com/qianfan/ais/console/onlineService)，这里建议开通ERNIE-Speed-128K，不用担心，这是免费的。<br>
**然后把Manyana/settings.yaml中chatGLM.model修改为 文心一言 并保存，重启bot即可**。<br>
## 讯飞星火配置方式
[参照](https://console.xfyun.cn/services/cbm) 找到spark lite，并保存apikey和apiSecret，填入api.yaml中sparkAI部分<br>
(如果你没有实名认证，需要先实名一下)<br>
然后**把Manyana/settings.yaml中chatGLM.model修改为 讯飞星火 并保存，重启bot即可**。<br>
## 对接gpt中转
实际上，这也是可以用来对接像kimi这些支持使用openaiSDK的模型的。api.yaml有对应配置项，自己看吧。不知道是啥就不用管这些。