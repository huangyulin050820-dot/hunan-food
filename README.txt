湘味入席｜湖南美食介绍网站

一、打开网站
1. 先完整解压 hunan-food-html-css.zip，不要在压缩包内部直接打开。
2. 双击 hunan-food 文件夹内的 index.html，用 Chrome / Edge 浏览器查看。
3. 不需要安装 Node.js、Java 或任何项目依赖。

二、在 VS Code 中编辑
1. 选择“文件 > 打开文件夹”，打开解压后的 hunan-food 文件夹。
2. index.html 是首页，style.css 是全站样式。
3. 修改并保存后，刷新浏览器查看效果。
4. 也可以选用 VS Code 的 Live Server 扩展预览，但不是必需。

三、文件说明
index.html     首页
dishes.html    招牌湘菜，5 道菜品
snacks.html    街头小吃，3 种风味
cities.html    城市风味，5 个地区
guide.html     搭配建议、折叠问答、品尝清单
sources.html   图片与内容参考来源
style.css      全站响应式 CSS
assets/        8 张来自互联网的菜品照片，统一转为 WebP

四、手机与电脑
同一套网页根据屏幕宽度自动切换排版，手机显示折叠菜单。
已检查 320px、390px 窄屏和 768px 平板宽度及电脑端布局。
手机需复制完整文件夹到可打开本地网页的环境，或将整站上传静态托管平台，通过网址访问。
电脑本地文件路径不能直接作为手机访问网址。

五、技术与图片
网站代码仅 HTML 和 CSS，不含 Java、JavaScript、框架或构建工具。
菜单、问答展开、锚点跳转和清单勾选均为浏览器原生功能。
清单不提供永久保存与跨设备同步。
图片来自网络，并非 AI 生成；为防止外链失效，随包附有 WebP 本地副本，可离线显示。
图像源站与版权说明见 sources.html；来源标注不等于商业授权。
替换图片时保持原文件名和 .webp 扩展名即可，或同步修改对应 HTML 的 src 路径。
