<html><head></head><body><h3><strong>什么是语义化 HTML？</strong></h3>
<p><strong>语义化 HTML（Semantic HTML）</strong> 是指使用 <strong>具有语义意义的 HTML 标签</strong>，让网页结构更加清晰、易读，并增强可访问性（Accessibility）。<br>
例如，相比于 <code inline="">&lt;div&gt;</code> 和 <code inline="">&lt;span&gt;</code> 这些 <strong>无语义</strong> 的标签，语义化标签如 <code inline="">&lt;header&gt;</code>, <code inline="">&lt;article&gt;</code>, <code inline="">&lt;nav&gt;</code> 等可以 <strong>清楚表达页面结构</strong>，使浏览器、开发者、搜索引擎更容易理解网页内容。</p>
<hr>
<h3><strong>常见的语义化标签</strong></h3>

语义化标签 | 作用
-- | --
<header> | 头部，通常包含 Logo、导航等
<nav> | 导航栏，包含链接菜单
<section> | 章节，表示页面中的独立内容块
<article> | 文章，独立的可复用内容（如博客文章）
<aside> | 侧边栏，存放辅助信息（广告、推荐内容等）
<footer> | 底部，包含版权、联系信息等
<main> | 主要内容，页面主体部分
<figure> | 图片或图表的容器，可配合 <figcaption> 说明
<mark> | 高亮文本
<time> | 时间信息


<hr>
<h3><strong>示例：语义化 HTML 页面结构</strong></h3>
<pre><code class="language-html">&lt;!DOCTYPE html&gt;
&lt;html lang="zh"&gt;
&lt;head&gt;
    &lt;meta charset="UTF-8"&gt;
    &lt;title&gt;语义化 HTML 示例&lt;/title&gt;
&lt;/head&gt;
&lt;body&gt;
    &lt;header&gt;
        &lt;h1&gt;我的博客&lt;/h1&gt;
        &lt;nav&gt;
            &lt;ul&gt;
                &lt;li&gt;&lt;a href="#"&gt;首页&lt;/a&gt;&lt;/li&gt;
                &lt;li&gt;&lt;a href="#"&gt;文章&lt;/a&gt;&lt;/li&gt;
                &lt;li&gt;&lt;a href="#"&gt;联系&lt;/a&gt;&lt;/li&gt;
            &lt;/ul&gt;
        &lt;/nav&gt;
    &lt;/header&gt;

    &lt;main&gt;
        &lt;article&gt;
            &lt;h2&gt;HTML 语义化的重要性&lt;/h2&gt;
            &lt;p&gt;使用语义化 HTML 能提高可读性和 SEO...&lt;/p&gt;
        &lt;/article&gt;
    &lt;/main&gt;

    &lt;aside&gt;
        &lt;h3&gt;推荐文章&lt;/h3&gt;
        &lt;ul&gt;
            &lt;li&gt;&lt;a href="#"&gt;如何优化 SEO&lt;/a&gt;&lt;/li&gt;
            &lt;li&gt;&lt;a href="#"&gt;前端开发最佳实践&lt;/a&gt;&lt;/li&gt;
        &lt;/ul&gt;
    &lt;/aside&gt;

    &lt;footer&gt;
        &lt;p&gt;© 2025 我的博客 | 联系我们&lt;/p&gt;
    &lt;/footer&gt;
&lt;/body&gt;
&lt;/html&gt;
</code></pre>
<p>🔹 这个结构 <strong>清晰、易读、语义化</strong>，比 <code inline="">&lt;div&gt;</code> 结构更直观！</p>
<hr>
<h3><strong>面试常见问题</strong></h3>
<ol>
<li>
<p><strong>什么是语义化 HTML？</strong><br>
使用 <strong>带有语义的标签</strong> 代替无语义的 <code inline="">&lt;div&gt;</code> 和 <code inline="">&lt;span&gt;</code>，提高可读性、SEO 和可访问性。</p>
</li>
<li>
<p><strong>语义化 HTML 对 SEO 有什么影响？</strong></p>
<ul>
<li>搜索引擎更容易理解网页结构，<strong>提高排名</strong>。</li>
<li><code inline="">&lt;article&gt;</code>, <code inline="">&lt;header&gt;</code>, <code inline="">&lt;nav&gt;</code> 等标签可以帮助 <strong>搜索引擎更好地索引网页内容</strong>。</li>
</ul>
</li>
<li>
<p><strong>为什么要使用 <code inline="">&lt;section&gt;</code> 而不是 <code inline="">&lt;div&gt;</code>？</strong></p>
<ul>
<li><code inline="">&lt;section&gt;</code> 表示网页的一个<strong>独立章节</strong>，比 <code inline="">&lt;div&gt;</code> 具有<strong>更强的语义性</strong>。</li>
<li>但如果只是单纯的布局用途，仍然可以使用 <code inline="">&lt;div&gt;</code>。</li>
</ul>
</li>
<li>
<p><strong>什么情况下还可以使用 <code inline="">&lt;div&gt;</code>？</strong></p>
<ul>
<li>仅用于 <strong>布局</strong>，不涉及语义结构时，例如：</li>
</ul>
<pre><code class="language-html">&lt;div class="container"&gt;
    &lt;div class="row"&gt;
        &lt;div class="col"&gt;内容&lt;/div&gt;
    &lt;/div&gt;
&lt;/div&gt;
</code></pre>
</li>
</ol>
<hr>
<h3><strong>总结</strong></h3>
<p>✅ <strong>语义化 HTML = 清晰结构 + 更好的 SEO + 可访问性提升 + 代码可读性更强</strong><br>
✅ <strong>优先使用 <code inline="">&lt;header&gt;</code>, <code inline="">&lt;nav&gt;</code>, <code inline="">&lt;main&gt;</code>, <code inline="">&lt;section&gt;</code> 等语义化标签</strong><br>
✅ <strong>仍可使用 <code inline="">&lt;div&gt;</code> 作为布局容器，但不应滥用</strong></p></body></html>