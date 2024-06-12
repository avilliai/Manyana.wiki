一些常见的问题
# 如何自定义语音合成的角色
查看config/settings.yaml，windows使用launcher-bot设置
如下所示，这里是配置区域
```
语音功能设置:
  #建议使用modelscopeTTS或firefly或outVits，其他模式需要额外部署。
  voicegenerate: modelscopeTTS  #语音合成模式 modelscopeTTS/firefly/outVits/vits,
  RateIfUnavailable: 0         #当设定的语音合成不可用时，默认使用vits合成的几率,中文几率可在最下方调整
  #当前modelscopeTTS可用角色["BT","塔菲","阿梓","otto","丁真","星瞳","东雪莲","嘉然","孙笑川","亚托克斯","文静","鹿鸣","奶绿","七海","恬豆","科比"]，该模式下任选其一填入即可
  speaker: "东雪莲"         #根据你的合成模式设定角色,modelscopeTTS看上面，firefly可用的speaker即https://fs.firefly.matce.cn/可用的speaker，vits则无需配置,outVits看https://api.lolimi.cn/?action=doc&id=181
  voiceLangType: "<zh>"    #默认语音合成语言类型，可选： <zh> <jp> <en>   目前仅在modelscopeTTS和firefly模式下生效,firefly模式下需要与speaker的语言类型匹配
  
  #下面的两个配置项，除非你自己额外搭了对应的服务，不然就别动。
  bert_speakers:    #自建bert_vits2语音合成配置，不知道是啥就别动
    - rriri         #如果搭建了，根据bert_vits_sever/characters.yaml填写所有可用的speakers，没自己搭bert_vits2就别动
  so_vits_speakers: #自建so-vits语音合成配置，不知道是啥就别动
    - riri          #没搭就别动。
```
| voicegenerate(语音合成模式) | 可用speaker | 解释  |
| ------------- | --------- | --- |
|    modelscopeTTS           |  ["BT","塔菲","阿梓","otto","丁真","星瞳","东雪莲","嘉然","孙笑川","亚托克斯","文静","鹿鸣","奶绿","七海","恬豆","科比"]         |    基于modelscope平台，即填即用，默认支持多种语言 |
|   firefly            |  [查看](https://fs.firefly.matce.cn/)可用的speaker         |大多数speaker都只支持一种语言类型，确保voiceLangType与其一致     |
|     outVits          |已弃用           |已弃用     |
|     vits          |(取决于装载的模型数量)           |本地vits合成，添加模型请[查看](https://github.com/avilliai/Manyana?tab=readme-ov-file#导入模型)，技术较为古老，不建议使用     |
|   so-vits            |   so_vits_speakers中选取        |需[自行搭建对应语音合成服务端](https://github.com/avilliai/Moe-SVC-api)     |
|     bert_vits2          |    bert_speakers中选取       |需[自行搭建对应语音合成服务端](https://github.com/avilliai/Bert_Vits2_Sever)，实际上modelscopeTTS就属于bert_vits2，但是可以通过modelscope使用从而无需本地搭建。     |
