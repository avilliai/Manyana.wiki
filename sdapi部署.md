部署sd教程，首先你要知道，这是白嫖kaggle的gpu，所以并不意味着永久可用。
每周30h，每次连续9h(?大概)，你可以通过自己制作账号切换脚本实现持久运行。
# kaggle部分
注册登录不用多说，**记得绑定手机号，不然用不了gpu和联网**。
## 1.copy&edit
[qqbot-sd-nyan-spawner](https://www.kaggle.com/code/spawnerqwq/qqbot-sd-nyan-spawner)
很显眼的copy&edit
![image.png](https://raw.githubusercontent.com/avilliai/imgBed/master/images/20241109234737.png)

## 2.byd我看你也找不到在哪验证手机号
![image.png](https://raw.githubusercontent.com/avilliai/imgBed/master/images/20241109235424.png)
## 3.验证完了回来
给这玩意打开
![image.png](https://raw.githubusercontent.com/avilliai/imgBed/master/images/20241109235711.png)
# cpolar部分
去[cpolar](https://dashboard.cpolar.com/get-started)注册(选免费套餐)，然后点验证，复制你的隧道 Authtoken
给 coplar密钥 换成你复制的Authtoken，这段代码在哪？byd自己翻去。
```python
# 接机器人看这里
# 去https://dashboard.cpolar.com/get-started点验证然后复制你的隧道 Authtoken把下面写着cpolar密钥的地方替换掉
# 要进的网址是紧跟输出的Forwarding后面的那个https网址,不要把后面那个class什么的包括进去
cpolar_use = True
if cpolar_use:
    !curl -L https://www.cpolar.com/static/downloads/install-release-cpolar.sh | sudo bash
    !cpolar version
    !cpolar authtoken cpolar密钥 #把cpolar密钥 整个换掉，换成你的authtoken
    def iframe_thread_1():
        !cpolar http 7860    #网页
    t1=threading.Thread(target=iframe_thread_1)
    t1.start()
    !wget -q -O - ipv4.icanhazip.com
    author = 'spawner'
```
# 知道了，启动去吧
![image.png](https://raw.githubusercontent.com/avilliai/imgBed/master/images/20241110000655.png)
**看着点你刚刚填了authtoken的那个代码块，它底下会出来你需要的链接**
![image.png](https://raw.githubusercontent.com/avilliai/imgBed/master/images/20241110000833.png)
把这个复制进Manyana/config/api.yaml的sdUrl，重启bot，你就可以在群里用了。
你也可以直接在浏览器打开这个链接