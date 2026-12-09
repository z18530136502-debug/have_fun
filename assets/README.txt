背景音乐放这里。

1) 把你的 mp3 文件放进这个文件夹，文件名改为：birthday.mp3
   完整路径应为：assets/birthday.mp3
   （文件名要和 HTML 顶部 BGM_CONFIG.src 里的路径一致；想换名字就同步改那一行）

2) 部署到 GitHub Pages：
   - html 文件和 assets 文件夹必须放在同一级目录
   - 建议把 html 改名为 index.html 放仓库根目录
   - 上传后访问 https://<你的用户名>.github.io/<仓库名>/ 即可

3) 如果用网络音乐链接（图床 / CDN / 自己的服务器），这个文件夹可以不用，
   直接把 HTML 顶部 BGM_CONFIG.src 改成完整 https 地址，例如：
   src: 'https://example.com/song.mp3'

注意：浏览器规定有声播放必须在用户首次交互（点击/触摸/按键）之后，
所以页面打开后需要先点一下画面，音乐会淡入并循环播放，这是正常行为。
mp3 文件不存在时页面不会报错，只是没有声音。
