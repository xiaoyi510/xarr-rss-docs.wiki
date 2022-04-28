## 简介
XArr-Rss可以简单理解为一个RSS转换器，它可以将各个BT|PT发布站点的RSS内容转换成Sonarr能正确识别的正规剧集信息RSS内容。它在整个自动化流程中扮演索引器的角色，定位与Prowlarr、Jackett类似，主要针对剧集类型影片尤其是动漫着重做了优化，可以和其它索引器互为补充。

## 反馈联系
QQ群: 996973766

## 系统预览图
![image](https://user-images.githubusercontent.com/20254874/165659548-69056fdf-7472-497f-a9ae-1dcac6b4df6c.png)


## 特点
1. 全剧集中文本地化 解决Sonarr中全英文的问题
2. 自定义匹配规则 想要匹配什么剧集完全自定义 => `自由点`
3. 超快速同步Sonarr,第三方RSS剧集信息,本地化影片数据
4. 作者超能肝


## 安装
### Docker
XArr-Rss Dokcer 镜像: [xiaoyi510/xarr-rss](https://hub.docker.com/r/xiaoyi510/xarr-rss)
```
# 拉取镜像
docker pull xiaoyi510/xarr-rss
# 创建容器
docker run -d --name xarr-rss --add-host=api.themoviedb.org:108.156.91.21 -e TZ=Asia/Shanghai -p 8086:8086 -v <你的本地路径>:/app/conf --restart unless-stopped xiaoyi510/xarr-rss:latest
```
**注:**
**需要映射路径 /app/conf**
**需要映射端口 8086**

### Unraid 安装
在Unraid中此处直接提供两个安装模板节点方式
```
# 作者模板安装节点
curl -sSL https://xarr.52nyg.com/unraid-template/config.sh | sh
# 人生观模板安装节点
curl -sSL https://file.lxg2016.com/assets/docker/xarr-rss/config.sh | sh
```

模板安装完成后 进入Docker 添加容器

![image](https://user-images.githubusercontent.com/20254874/165658938-67dfdc97-4731-4b80-8ab2-a6f4c0a32e31.png)

配置上帅气的本地端口号
![image](https://user-images.githubusercontent.com/20254874/165667549-41d6a006-a95b-419a-97ee-916e4f9641a6.png)



学Unraid扩展知识可以看看人生观大佬的教程 [www.lxg2016.com](https://www.lxg2016.com/)


### 群晖
**1. 下载镜像**

  1. 打开Dokcer 
  2. 打开注册表
  3. 搜索 xarr-rss
  4. 双击下载镜像
![image](https://user-images.githubusercontent.com/20254874/165658265-3d7ada2d-35b2-4674-814f-5141cf572efa.png)

**2. 下载镜像完成后创建容器**
1. 双击映像中的xarr-rss镜像
![image](https://user-images.githubusercontent.com/20254874/165658512-7d26cbaa-55d5-4d9a-a9ca-8d9515c59017.png)
2. 点击高级设置-存储空间 添加目录映射 容器内的目录为`/app/conf`
![image](https://user-images.githubusercontent.com/20254874/165658609-f8a8a7c5-5279-4f8f-958f-182721febd9c.png)
3. 设置端口 
  本地端口为你的主机使用的端口
![image](https://user-images.githubusercontent.com/20254874/165658795-08de6068-3587-4284-9f01-dcdf31db2441.png)



## 赞助

> 支付宝

![image](https://user-images.githubusercontent.com/20254874/165667909-054d86a5-7a07-4e41-b096-cfcea0dd03a5.png)

> 微信

![image](https://user-images.githubusercontent.com/20254874/165667919-8068eb21-a338-4962-88f9-1a68b8f58f61.png)


