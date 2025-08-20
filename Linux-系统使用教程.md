------
### Linux 系统使用教程
#### 下载

> [!TIP]
>
> 推荐下载在 linux系统的 /opt 目录下 亦可以自行调整


```
git clone https://github.com/anyliew/meme_emoji_nsfw /opt/meme_emoji_nsfw/
```
> [!TIP]
>
> 网络不好推荐这个
```
git clone https://ghfast.top/https://github.com/anyliew/meme_emoji_nsfw /opt/meme_emoji_nsfw/
```



#### 添加配置文件
> [!IMPORTANT]
> 文件名以及路径 : /root/.config/meme_generator/config.toml
>
> 我默认使用root账户的，非root用户请自行判断替换
>
>  [meme-generator](https://github.com/MemeCrafters/meme-generator) 第一次运行会生成这个文件，没有的话自行手动创建

config.toml 配置内容如下：

```
[meme]
load_builtin_memes = true  # 是否加载内置表情包
meme_dirs = ["/opt/meme_emoji_nsfw/emoji"]  # 加载其他位置的表情包，填写文件夹路径
```
#### 更新 
> [!CAUTION]
> 通过Git 版本控制系统中一个常用的命令，用于从远程仓库获取最新代码并合并到本地
> 从而到达更新获取最新的 meme_emoji_nsfw 表情包内容
```
cd /opt/meme_emoji_nsfw/ && git pull
```