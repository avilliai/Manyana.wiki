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
| sparkAI                  | 讯飞星火的模型，免费[申请](https://console.xfyun.cn/services/cbm)                                                                                         | sparkAI下属的appkey和appsecret                 | lite版免费，响应快，无代理首选                            |
| Gemini                        | 谷歌Gemini，在这里[申请apikey](https://ai.google.dev/tutorials/setup?hl=zh-cn)，需配置proxy或[GeminiRevProxy](https://github.com/avilliai/Manyana/issues/17)                                                      | gemini<br>proxy或[GeminiRevProxy](https://github.com/avilliai/Manyana/issues/17)              | 免费，稳定,推荐                                     |
| random | 免费，免费模型均收集自网络，不保证稳定性。配置random&PriorityModel以调整优先级                                                                                                                 | 【无需配置】                    | 免费，稳定，无需代理，全局代理模式下无法使用，学着用规则代理/pac吧哥                               |
| gpt3.5                        | 官方gpt3.5，需要填写代理proxy项                                                                                                                | openai-keys<br>proxy      | 不建议使用，官方贵，并且需要配置代理                               |
| Cozi                          | GPT4，基于[coze-discord](https://github.com/deanxv/coze-discord-proxy)，教程请查看[Here](https://github.com/avilliai/Manyana/issues/4)，最好配置代理 | cozi<br>proxy(建议)         | 不推荐。需要discord小号，每个账号每天都有次数限制(gpt4 100次/天)，可配置多个小号 |