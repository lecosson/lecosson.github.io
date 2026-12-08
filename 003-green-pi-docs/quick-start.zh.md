<!-- quick-start.zh.md: translation of quick-start.md. Change all languages together. -->

# Green π — 搜索整个网站，而不只是一个页面

<select aria-label="Language" onchange="location.href = this.value"><option value="quick-start.html">English</option><option value="quick-start.de.html">Deutsch</option><option value="quick-start.es.html">Español</option><option value="quick-start.fr.html">Français</option><option value="quick-start.it.html">Italiano</option><option value="quick-start.pl.html">Polski</option><option value="quick-start.ru.html">Русский</option><option value="quick-start.uk.html">Українська</option><option value="quick-start.be.html">Беларуская</option><option value="quick-start.pt.html">Português</option><option value="quick-start.tr.html">Türkçe</option><option value="quick-start.id.html">Bahasa Indonesia</option><option value="quick-start.hi.html">हिन्दी</option><option value="quick-start.zh.html" selected>简体中文</option><option value="quick-start.ko.html">한국어</option><option value="quick-start.ja.html">日本語</option><option value="quick-start.ar.html">العربية</option><option value="quick-start.he.html">עברית</option></select>

*Green π 1.4*

哪些页面还写着旧价格？哪张图片没有 `alt`？哪些页面链接到了你正要删除的页面？这类问题，Green π 几秒钟就能给出答案。

![扫描一次，想搜多少次都可以](images/how-it-works.svg)

## 三个步骤

1. 打开你网站的任意页面，点击工具栏中的 Green π 图标。
2. 点击 **扫描站点** — 站点地图中列出的页面会保存到你的设备上。
3. 选择搜索类型，输入查询内容，然后按 Enter。

## 试试这些

- 文本 `free shipping` — 访客能看到这些文字的页面
- 源代码 `gtm.js` — HTML 中包含这个字符串的页面
- CSS `img:not([alt])` — 含有缺少 alt 文本的图片的页面
- XPath `//h2[not(preceding::h1)]` — h2 出现在所有 h1 之前的页面

也可以在页面上右键点击选中的文字、链接或图片，直接从菜单中搜索。

所有数据都留在你的设备上，不会发送到任何地方。扩展程序的语言可以在“设置”（齿轮按钮）中选择。

完整指南：[guide.zh.md](guide.zh.md)

Chrome Web Store: [Green π: site.querySelectorAll](https://chromewebstore.google.com/detail/khcaogcjgkkfaofmoiamdoebphjpanil)
