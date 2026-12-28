---
layout: default
title: 欢迎来到我的博客!
---

<div class="layout">

<main>
  <section class="hero">
    <div class="avatar">👨‍💻</div>
    <div>
      <h1>你好，我是 <span class="hl">lucas</span></h1>
      <p class="tag">CS 研究生 · 在让算法看懂模糊的旧图 · 从“能跑就行”向“优雅代码”进阶</p>
      <div class="links">
        <a href="https://github.com/nfesbyte" target="_blank">GitHub</a>
        <a href="#">Email</a><!-- TODO: 换成 mailto:你的邮箱 -->
        <a href="{{ '/feed.xml' | relative_url }}">RSS</a>
      </div>
    </div>
  </section>

  <section class="about">
    <div class="about-grid">
      <div class="about-col">
        <div class="label">最近在忙</div>
        <ul>
          <li>让算法看懂模糊的旧图（它还在“发愣”）</li>
          <li>和论文草稿“相爱相杀”</li>
        </ul>
      </div>
      <div class="about-col">
        <div class="label">正在学</div>
        <ul>
          <li>学术数学公式</li>
          <li>把大模型跑起来不砸键盘</li>
          <li>沟通技巧 101</li>
        </ul>
      </div>
      <div class="about-col">
        <div class="label">随便聊聊</div>
        <ul>
          <li>数码产品 / 旧设备续命</li>
          <li>网络折腾心得</li>
          <li>带带小白的练手项目</li>
        </ul>
      </div>
    </div>
    <div class="about-foot"><b>⚡</b> 通宵修好一个 bug 的成就感最真实；觉得文字比逻辑更有温度。</div>
  </section>

  <div class="sec-head">
    <h2>最近的文章</h2>
    <a class="see-all" href="{{ '/blog.html' | relative_url }}">全部文章 →</a>
  </div>

  <section class="post-grid">
    {% for p in site.posts | first: 3 %}
    <a class="post-card" href="{{ p.url | relative_url }}">
      {% if p.image %}
      <div class="cover" style="background-image:url('{{ p.image }}')"></div>
      {% endif %}
      <div class="pc-body">
        <div class="t">{{ p.title }}</div>
        <div class="meta">
          <time>{{ p.date | date: "%Y-%m" }}</time>
          {% for t in p.tags %}<span class="chip">{{ t }}</span>{% endfor %}
        </div>
      </div>
    </a>
    {% endfor %}
  </section>

  <p class="home-quote">“代码没跑通是常态，跑通了那是运气。加油，打工人。”</p>
</main>

<aside class="sidebar">
  <div class="side-card">
    <div class="profile">
      <div class="p-av">👨‍💻</div>
      <div>
        <div class="p-name">lucas</div>
        <div class="p-bio">CS 研一 · 图像修复方向<br>文字比逻辑更有温度</div>
      </div>
    </div>
    <div class="soc">
      <a href="https://github.com/nfesbyte" target="_blank">GitHub</a>
      <a href="{{ '/feed.xml' | relative_url }}">RSS</a>
      <a href="#">Email</a>
    </div>
  </div>

  <div class="side-card">
    <div class="label">标签</div>
    <div class="tags-cloud">
      {% for tag in site.tags %}
      <a class="chip" href="{{ '/blog.html?tag=' | relative_url }}{{ tag | first | url_encode }}">
        <span>{{ tag | first }}</span><span class="n">×{{ tag | last | size }}</span>
      </a>
      {% endfor %}
    </div>
  </div>

  <div class="side-card">
    <div class="label">站点</div>
    <div class="stats">
      <div><b>{{ site.posts | size }}</b><span>文章</span></div>
      <div><b>{{ site.tags | size }}</b><span>标签</span></div>
      <div><b>∞</b><span>更新中</span></div>
    </div>
    <a class="rss" href="{{ '/feed.xml' | relative_url }}">订阅 RSS →</a>
  </div>
</aside>

</div>
