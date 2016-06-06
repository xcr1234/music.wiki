
首先获取项目

`git clone https://git.coding.net/xcr_abcd/music.git`

项目中最核心的就是[../js/lrc.js](js/lrc.js)了，它不依赖于jQuery，但您可以选择与jQuery一同使用。

共有4个demo，分别是libai.html、81.html、video.html、music.html，您可以打开index.html查看总汇。

由于动态读取歌词.lrc文件需要用ajax技术，所以不要双击直接打开，您应该使用HTTP服务器（例如tomcat,jelly)，部署到服务器上运行。


首先读取歌词文件：
`var lrc = loadLrc(div,lrc歌词文件路径)`
这行代码读取歌词文件，并创建p标签添加到div中，并返回lyric对象。

然后关联audio对象和lyric对象，实现歌词与audio的同步播放（同样也支持video标签）

`activeAudio(audio,lrc)`

html上应该是这样的结构：
`<div class="div1">`
    `<div class="div2"></div>`
`</div>`

div2设置margin-top为-80px,div1设置overflow:hidden

lryic对象的fix属性是行距离,比如p标签的height是15px，margin-top:15px。 那么fix就应该设置为30。

active/normal支持全局/局部配置，具体实例见libal.html和music.html