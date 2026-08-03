---
title: "FastAPI 基础"
description: "FastAPI 入门：创建第一个 API 接口"
pubDate: "2026-06-05"
category: "Astro"
series: "Astro 基础入门"
order: 5
tags: ["Python", "FastAPI", "Backend"]
---





const { frontmatter = {} } = Astro.props;

const {
  title = "Python Dev Blog",
  description = "",
  date = "June 2026",
  tags = [],
  toc = []
} = frontmatter;


<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>{title}</title>
  </head>

  <body>
    <div class="site-layout">
      <!-- Left Sidebar -->
      <aside class="left-sidebar">
        <div class="profile">
          <a href="/" class="brand">💾 Python Dev Blog</a>
          <div class="theme-dot"></div>
        </div>

        <hr />

        <section>
          <h3>About Me</h3>
          <p>
            I'm a developer learning backend, Python, FastAPI, and fullstack web development.
            This is my digital garden. 🌱
          </p>
        </section>

        <hr />

        <nav class="side-nav">
          <a href="/">📰 Blog</a>
          <a href="/blog/fastapi-basics/">📝 Notes</a>
          <a href="#">👨‍💻 Projects</a>
          <a href="#">💾 About Me</a>
        </nav>

        <hr />

        <section>
          <h3>Stay Connected</h3>
          <a href="#">Email signup</a>
          <a href="#">GitHub</a>
          <a href="#">RSS feed</a>
        </section>
      </aside>

      <!-- Main Article -->
      <main class="main-content">
        <article class="article">
          <div class="article-icon">🪶</div>

          <div class="article-meta">
            <span>{date}</span>
            <span>丨</span>
            <span>Comments</span>
          </div>

          <h1>{title}</h1>

          {description && <p class="description">{description}</p>}

          {tags.length > 0 && (
            <div class="tags">
              {tags.map((tag) => <span>{tag}</span>)}
            </div>
          )}

          <div class="article-content">
            <slot />
          </div>
        </article>
      </main>

      <!-- Right Table of Contents -->
      <aside class="right-sidebar">
        <div class="toc-box">
          <h3>Table of Contents</h3>

          {toc.length > 0 ? (
            <ul>
              {toc.map((item) => (
                <li>
                  <a href={`#${item.id}`}>{item.text}</a>
                </li>
              ))}
            </ul>
          ) : (
            <ul>
              <li><a href="#introduction">Introduction</a></li>
              <li><a href="#sync">同步</a></li>
              <li><a href="#async">异步</a></li>
              <li><a href="#conclusion">Conclusion</a></li>
            </ul>
          )}
        </div>
      </aside>
    </div>
  </body>
</html>

<style>
  :global(*) {
    box-sizing: border-box;
  }

  :global(html) {
    font-family:
      Inter,
      -apple-system,
      BlinkMacSystemFont,
      "Segoe UI",
      Roboto,
      Arial,
      sans-serif;
    background: #fbf7ed;
    color: #222;
    scroll-behavior: smooth;
  }

  :global(body) {
    margin: 0;
    background: #fbf7ed;
  }

  .site-layout {
    max-width: 1380px;
    margin: 0 auto;
    display: grid;
    grid-template-columns: 260px minmax(0, 760px) 260px;
    min-height: 100vh;
  }

  /* Left Sidebar */
  .left-sidebar {
    padding: 34px 28px;
    border-right: 1px solid #e7dcc4;
    position: sticky;
    top: 0;
    height: 100vh;
    background: #fbf7ed;
  }

  .profile {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }

  .brand {
    font-size: 17px;
    font-weight: 800;
    color: #202020;
    text-decoration: none;
  }

  .theme-dot {
    width: 16px;
    height: 16px;
    background: #b83280;
    border-radius: 50%;
  }

  .left-sidebar hr {
    border: none;
    border-top: 1px solid #e7dcc4;
    margin: 28px 0;
  }

  .left-sidebar h3 {
    font-size: 16px;
    margin: 0 0 14px;
  }

  .left-sidebar p {
    font-size: 15px;
    line-height: 1.65;
    color: #444;
  }

  .left-sidebar a {
    display: block;
    color: #333;
    text-decoration: none;
    margin-bottom: 12px;
    font-size: 15px;
  }

  .left-sidebar a:hover {
    color: #b83280;
  }

  .side-nav a {
    font-size: 16px;
  }

  /* Main */
  .main-content {
    padding: 52px 48px 80px;
  }

  .article {
    max-width: 760px;
  }

  .article-icon {
    font-size: 54px;
    margin-bottom: 18px;
  }

  .article-meta {
    color: #6b5f4a;
    font-size: 14px;
    margin-bottom: 14px;
  }

  .article h1 {
    font-size: 46px;
    line-height: 1.12;
    letter-spacing: -1.5px;
    margin: 0 0 18px;
    color: #202020;
  }

  .description {
    font-size: 18px;
    color: #555;
    line-height: 1.7;
    margin-bottom: 20px;
  }

  .tags {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin: 18px 0 44px;
  }

  .tags span {
    font-size: 13px;
    font-weight: 600;
    background: #eee3c8;
    border: 1px solid #d8c99f;
    color: #333;
    padding: 5px 10px;
    border-radius: 6px;
  }

  /* Markdown Content */
  :global(.article-content) {
    margin-top: 42px;
  }

  :global(.article-content h1) {
    display: none;
  }

  :global(.article-content h2) {
    font-size: 32px;
    line-height: 1.25;
    margin: 58px 0 18px;
    color: #202020;
    padding-bottom: 10px;
    border-bottom: 1px solid #e7dcc4;
  }

  :global(.article-content h3) {
    font-size: 23px;
    margin: 36px 0 14px;
  }

  :global(.article-content p),
  :global(.article-content li) {
    font-size: 17px;
    line-height: 1.85;
    color: #333;
  }

  :global(.article-content ul),
  :global(.article-content ol) {
    padding-left: 24px;
  }

  :global(.article-content li) {
    margin-bottom: 10px;
  }

  :global(.article-content a) {
    color: #b83280;
    text-decoration: underline;
    text-decoration-style: dotted;
    font-weight: 600;
  }

  :global(.article-content img) {
    max-width: 100%;
    width: 100%;
    height: auto;
    display: block;
    margin: 34px auto;
    border-radius: 10px;
    border: 1px solid #e7dcc4;
  }

  :global(.article-content pre) {
    max-width: 100%;
    overflow-x: auto;
    padding: 20px;
    border-radius: 8px;
    background: #1f2933 !important;
    margin: 24px 0;
  }

  :global(.article-content code) {
    font-family: "SFMono-Regular", Consolas, "Liberation Mono", monospace;
    font-size: 14px;
  }

  :global(.article-content p code),
  :global(.article-content li code) {
    background: #eee3c8;
    border: 1px solid #d8c99f;
    color: #9d174d;
    padding: 2px 6px;
    border-radius: 5px;
  }

  /* Right TOC */
  .right-sidebar {
    padding: 330px 24px 40px 10px;
  }

  .toc-box {
    position: sticky;
    top: 40px;
  }

  .toc-box h3 {
    font-size: 16px;
    margin-bottom: 14px;
  }

  .toc-box ul {
    list-style: none;
    padding: 0;
    margin: 0;
  }

  .toc-box li {
    margin-bottom: 9px;
  }

  .toc-box a {
    display: block;
    color: #555;
    text-decoration: none;
    font-size: 14px;
    line-height: 1.4;
    padding: 5px 10px;
    border-radius: 6px;
  }

  .toc-box a:hover {
    color: #b83280;
    background: #eee3c8;
  }

  /* Responsive */
  @media (max-width: 1100px) {
    .site-layout {
      grid-template-columns: 220px minmax(0, 1fr);
    }

    .right-sidebar {
      display: none;
    }
  }

  @media (max-width: 800px) {
    .site-layout {
      display: block;
    }

    .left-sidebar {
      position: static;
      height: auto;
      border-right: none;
      border-bottom: 1px solid #e7dcc4;
    }

    .main-content {
      padding: 36px 20px 60px;
    }

    .article h1 {
      font-size: 34px;
    }

    :global(.article-content h2) {
      font-size: 26px;
    }

    :global(.article-content p),
    :global(.article-content li) {
      font-size: 16px;
    }
  }
</style>


