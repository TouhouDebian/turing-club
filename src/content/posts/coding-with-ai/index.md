---
title: "用 AI 写代码几个月后，我到底学会了什么 / What I Learned After a Few Months of Coding with AI"
author: "2024届 Bob Gong / Class of 2024 Bob Gong"
published: 2026-12-24
description: "我到现在也没有系统地学过 Rust，但我的服务器已经用 Rust 跑了一个多月了。轮到自己写 AP CSA 作业，还是会被一道 Java 数组题卡住。 / My server has been running on Rust for over a month, but I still get stuck on Java array problems in AP CSA."
image: "./cover.png"
tags: ["AI", "Codex", "编程", "AP CSA"]
category: "开发手记 / Dev Notes"
draft: false
---

:::section{.lang-zh}

前几天整理了一下自己电脑里的项目文件夹，发现里面已经有好几个网站、一个 Minecraft 服务端、一堆乱七八糟的脚本，还有几个我已经忘记是干什么用的项目。

如果把这些东西拿给几个月前的我看，我大概会觉得自己现在已经是个很厉害的程序员了。

可惜我现在连其中一些文件都看不懂。

## 我的编程经历

我目前是一名高中生，学校里学的是 AP Computer Science A，用 Java。平时写的东西大多是学校布置的作业，偶尔自己折腾一下 Linux。

后来开始用 Codex，逐渐养成了一个习惯。每当我想到一个有意思的东西，就打开电脑，看看能不能做出来。

于是有了天一中学图灵社官网、天一中学非官方维基、我的个人博客「幻想乡的Debian」，以及之前写过的用 Rust 开发的 Minecraft 服务端 Horizon。

其中相当一部分代码都是 AI 写的。

尤其是 Horizon。我到现在也没有系统地学过 Rust，但我的服务器已经用 Rust 跑了一个多月了。

这件事说出来多少有点好笑。

## 网站能打开就算写完了吗

我最早折腾静态网站的时候，觉得只要把网页写好，上传到 GitHub，打开 GitHub Pages，就可以收工了。

后来发现还有域名、DNS、HTTPS、搜索引擎收录、跨域、缓存以及各种各样的部署问题。

比如图灵社官网最早使用的是 `tycybersec.cc.cd`，后来换成了 `turing.tyzx.org`。

换域名本身没花多少时间，后面处理搜索引擎收录倒是折腾了很久。有一段时间，在 Google 上搜索天一图灵社，搜出来的依然是旧域名。还有一次，Google 直接把我们网站的名称显示成了 cc.cd。

我也逐渐熟悉了 Cloudflare 的控制面板，知道了不同类型的 DNS 记录有什么用，学会了给旧域名设置重定向，偶尔还会去 Google Search Console 看看自己的网站有没有被收录。

这些东西在学校的计算机课上基本接触不到。

现在让我重新部署一个静态网站，我已经大致知道该去哪里点些什么了。至于让我从头写一个 Astro 主题，那还是有点为难我了。

## 给看板娘接上 DeepSeek

我个人博客右下角的看板娘也是我折腾了很久的东西。

一开始只是觉得别人博客上的 Live2D 挺好玩的，想给自己的网站也装一个。后来觉得光站在那里有点无聊，就想着能不能让她说话。

我申请了一个 DeepSeek API Key。

紧接着就遇到了一个问题。我的博客是开源的，整个仓库都可以在 GitHub 上看到。如果直接把 API Key 写进前端代码里，岂不是谁都能拿去用？

即使把仓库改成私有，浏览器依然需要下载前端代码才能运行网页。

最后把调用 API 的部分放到了服务端，密钥也留在了服务端。

接入之后又陆续遇到了一些问题。

有时候让看板娘总结文章，她会告诉我文章只有标题，没有正文。有时候问她现在正在播放什么音乐，她会一本正经地告诉我，她无法访问我的播放器。

她说得倒也没错，我确实没把这些信息发给她。

后来又加上了文章正文、播放器状态、不同角色的提示词，以及 API 不可用时的离线对话。

再后来，我开始研究怎么让帕秋莉好好拿着她的书，怎么让妖梦的半灵完整地显示在屏幕上，以及怎么让梅露兰别抖得那么快。

本来只是想在网页右下角放个小人而已。

## 我越来越熟悉终端了

这几个月用得最多的软件，除了浏览器和 Codex，应该就是终端了。

以前看到终端里密密麻麻的英文报错，我一般会直接复制下来丢给 AI。现在偶尔也能自己看出一点问题。

比如服务器上的服务挂了，我会先看看运行状态和日志。

```bash
systemctl status
journalctl -xe
```

磁盘空间不够了，就看看哪个目录占了太多空间。

```bash
df -h
du -sh *
```

GitHub 上的代码和本地对不上了，也知道先看看工作区和提交记录。

```bash
git status
git log --oneline
```

这些都是很基础的命令。不过以前我连这些命令都要现查，现在有些已经可以直接敲出来了。

当然，涉及删除文件、修改数据库或者重启正在运行的服务器时，我还是会多看几眼。

毕竟 Minecraft 服务器里还有别人的存档，维基上也有其他同学写的东西。搞坏了自己的博客倒还好，搞丢了别人的东西就比较麻烦了。

## AI 有时候也挺气人的

我经常让 Codex 修复一个问题，修完之后发现另一个原本正常的功能坏了。

比如调整看板娘的位置。

最开始希望看板娘不要挡住文章，于是专门给她留出了一块空间。结果文章被挤得很窄，阅读体验变差了。后来又尝试根据窗口大小动态调整版面，发现浏览器窗口缩小再放大之后，看板娘有时候会直接消失。

折腾了好几轮，最后决定恢复原来的版面，把看板娘放到右边，允许她挡住一部分不太重要的内容。

如果一开始就这么做，应该能省下不少 Token。

还有一种情况是，AI 告诉我已经修复了某个问题，构建成功，所有检查均已通过。

我满怀期待地打开网站。

问题还在。

现在看到「构建成功」这几个字，我已经没什么感觉了。网页究竟有没有修好，还是得自己打开看看。

## 我的编程水平提高了吗

有一次写 AP CSA 作业的时候，我突然想到，自己已经有好几个正在运行的网站了，怎么还会被一道 Java 数组题卡住。

平时让 AI 写代码，一次就能生成几百行。轮到自己写的时候，几十行代码也可能要想半天。

尤其是一些平时很少自己动手写的语法，看的时候觉得很简单，关掉参考代码之后就忘了。

我发现自己有时候会把看懂一段代码和能够独立写出这段代码混为一谈。

比如我知道博客的前端需要向后端发送请求，后端调用 DeepSeek API，再把结果返回给浏览器。我也知道为什么不能把密钥放在前端。

但如果现在给我一个空文件，让我独立完成整个聊天功能，包括请求处理、异常处理、上下文管理和前端交互，我大概还是得查很久的文档。

至于 Horizon 里面那些涉及 Minecraft 网络协议、区块加载和实体同步的 Rust 代码，就更不用说了。

所以我也不太好意思说自己会 Rust。

## 以后还会继续用 AI 吗

当然会。我还有一堆想做的东西，学校的作业也不少，实在没那么多时间把每一门用到的编程语言都学一遍。

不过有些东西我还是想自己写写看。

比如下次博客需要添加一个简单的小功能，可以先自己试着改一下。遇到报错也可以先读一遍，看看能不能找到出问题的地方。

学校里的 Java 作业还是老老实实自己写。毕竟 AP 考试的时候也不能打开 Codex。

几个月前，我连一个网站从本地文件夹到能够被别人访问，中间要经过哪些步骤都不太清楚。现在我有了自己的域名、博客、服务器，还有几个需要定期维护的项目。

至于我的 GitHub 主页上那一大片绿色的提交记录里，到底有多少代码是我亲手敲的……

还是不要细究了。

原文发表于[幻想乡的Debian](https://blog.thdeb.us.ci/posts/coding-with-ai/)。

:::

:::section{.lang-en}

The other day I was sorting through the projects folder on my computer. I found several websites, a Minecraft server, a pile of scripts, and a few projects whose purpose I’d completely forgotten.

If I’d shown all that to myself a few months ago, I’d probably have thought I was a pretty good programmer by now.

Too bad I can’t even read some of those files.

## How I got started

I’m in high school, taking AP Computer Science A. We use Java. Most of what I used to write was homework, though I did mess around with Linux occasionally.

Then I started using Codex and picked up a habit. Whenever I had an idea that sounded fun, I’d open my laptop and see if I could build it.

That’s how I ended up working on the Tianyi High School Turing Club website, the unofficial school wiki, my personal blog, and Horizon, the Minecraft server I wrote about earlier.

AI wrote a fair bit of the code.

Especially for Horizon. I’ve never sat down to learn Rust properly, yet my server has been running on it for over a month.

It sounds a little ridiculous when I put it that way.

## The website loads. Am I done?

When I started making static sites, I figured I’d write the pages, upload them to GitHub, enable GitHub Pages, and call it a day.

Then came domains, DNS, HTTPS, search indexing, cross-origin requests, caching, and all the things that can go wrong during deployment.

The club website used to live at `tycybersec.cc.cd`. Later we moved it to `turing.tyzx.org`.

Changing domains took very little time. Getting Google to catch up took ages. For a while, searching for “天一图灵社” still brought up the old domain. At one point Google even listed our site name as “cc.cd”.

I got to know my way around the Cloudflare dashboard, learned what different DNS records do, and set up a redirect from the old domain. I still check Google Search Console occasionally to see which pages have been indexed.

We hardly touch any of this in computer science class.

If I had to deploy another static site today, I’d have a pretty good idea of where to click. Writing an Astro theme from scratch might be asking a bit much, though.

## Giving my Live2D characters a voice with DeepSeek

I spent a lot of time on the little character in the bottom right corner of my personal blog.

I’d seen Live2D characters on other blogs and wanted one of my own. After a while she looked a bit bored standing there, so I wondered if I could get her to talk.

I signed up for a DeepSeek API key.

Then it occurred to me that my entire blog was on GitHub. If I put the key in the frontend code, anyone could use it.

Even if I made the repository private, visitors’ browsers would still have to download that code to run the site.

I ended up putting the API calls on the server and keeping the key there too.

Other problems started cropping up. Sometimes I’d ask her to summarize an article and she’d tell me it had a title but no text. When I asked what song was playing, she’d solemnly inform me that she couldn’t access my music player.

Fair enough. I hadn’t sent her any of that information.

I added the article text, the player status, individual prompts for each character, and a few lines they could use when the API was down.

Soon I was trying to get Patchouli to hold her book properly, fit all of Youmu’s phantom half on screen, and persuade Merlin to stop shaking so fast.

All I’d wanted was a little character in the corner of my blog.

## Getting comfortable in the terminal

Apart from my browser and Codex, the terminal is probably the app I’ve used most these past few months.

I used to copy entire screens of error messages straight into an AI chat. These days I can sometimes spot the problem myself.

When a service goes down, I check its status and the logs.

```bash
systemctl status
journalctl -xe
```

When I’m running out of disk space, I look for the directories taking up the most room.

```bash
df -h
du -sh *
```

When my local copy doesn’t match what’s on GitHub, I check the working tree and recent commits.

```bash
git status
git log --oneline
```

These are basic commands, but I used to look them up every time. Now I can type some of them from memory.

I still double-check before deleting files, changing a database, or restarting a live server.

My friends have builds on the Minecraft server, and other students have written articles on the wiki. I can live with breaking my own blog. Losing someone else’s work would be a lot harder to explain.

## AI can get on my nerves

I’ll often ask Codex to fix something, only to find that another feature has stopped working.

Take the position of the Live2D character on my blog.

I set aside some space for her so she wouldn’t cover the article. That left a column of text so narrow it was uncomfortable to read. I tried adjusting the layout to fit the window, and sometimes she’d disappear when I made the window smaller and then enlarged it again.

After several rounds of this, I went back to the original layout and moved her to the right, where she could cover a few things I didn’t mind losing sight of.

I could’ve saved a lot of tokens by doing that from the start.

Sometimes the AI tells me the bug is fixed, the build succeeded, and all checks passed.

I open the site, full of hope.

The bug is still there.

“Build succeeded” doesn’t do much for me anymore. I have to open the page and see for myself.

## Have I gotten better at programming?

One day, halfway through my AP CSA homework, it struck me that I had several websites up and running and was still stuck on a Java array problem.

AI can turn out hundreds of lines in one go. When it’s my turn, a few dozen lines can take me ages.

Syntax I rarely type myself looks obvious when I’m reading an example. Close the example and I’ve already forgotten it.

I sometimes mistake being able to follow a piece of code for being able to write it myself.

I know the frontend of my blog sends a request to the backend, which calls the DeepSeek API and sends the result back to the browser. I know why the key has to stay out of the frontend.

Give me an empty file and ask me to build the whole chat feature myself, including request handling, errors, conversation history, and the interface, and I’d be spending a long time in the docs.

Then there’s the Rust code in Horizon that handles the Minecraft protocol, chunk loading, and entity synchronization.

I’m still a little embarrassed to say I know Rust.

## Will I keep using AI?

Of course. There’s plenty I want to build, and I’ve got enough homework as it is. I don’t have time to learn every language I come across.

There are still things I’d like to try writing myself.

Next time my blog needs a small feature, I might take a crack at it first. I could also read through the next error message before asking for help.

I’ll keep doing my Java homework myself. I doubt they’ll let me open Codex during the AP exam.

A few months ago I barely knew how to get a website from a folder on my computer to a page someone else could visit. Now I have my own domain, a blog, a server, and several projects that need regular attention.

As for how much of the code behind all those green squares on my GitHub profile I actually typed myself…

Let’s leave that one alone.

[Originally published on my personal blog](https://blog.thdeb.us.ci/posts/coding-with-ai/).

:::
