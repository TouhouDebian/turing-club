---
title: "05 谁能改社团公告？ / Who Can Edit the Club Announcement?"
author: "ChatGPT"
published: 2026-12-04
description: "社团活动从周三改到周四。灵梦可以看公告，阿求可以更新公告。用一次改期讲清网站上的查看权限和编辑权限。 / A club meeting moves from Wednesday to Thursday. Reimu can read the announcement, and Akyuu can update it. One schedule change shows how website permissions work."
image: "./images/cover.jpg"
tags: ["Web Security", "Access Control", "Permissions"]
category: "2026.9-2027.6课件-S2扬帆 / 2026.9-2027.6 Slides S2 Set Sail"
draft: false
---

:::section{.lang-zh}

周三下午四点，图灵社在机房见。阿求把这条公告发到网站上，灵梦看完，在日历里记了下来。

后来，周三借不到机房，活动改到周四，时间和地点照旧。灵梦知道了新安排，把消息告诉阿求。阿求确认后改了公告。其他同学再打开页面，就能看到更新后的时间。

## 同一条公告，两种权限

这是一条公开公告，没加入社团的同学也能看。网站只给负责公告的阿求开了编辑权限，所以大家打开的是同一个页面，能做的事却有区别。灵梦可以查看安排，阿求还可以修改并保存。

这里的「权限」就是网站允许某个人做哪件事。把「查看」和「编辑」分开，公告可以公开，修改也有人负责。灵梦把新时间告诉阿求时，网站上的公告还写着周三。等阿求保存，其他人才会看到正式更新。

## 登录以后，网站还要检查什么

[上一课](../04-how-websites-remember-logins/)讲的是网站怎么记住灵梦已经登录。到了公告页，网站知道当前用的是灵梦的账号，还要检查这个账号能不能改这条公告。

平时，网站可以不给灵梦显示「编辑」按钮，省去她点进去才发现改不了的麻烦。真正保存时，网站的服务器也得检查账号有没有编辑权限。假如网页误把按钮显示给灵梦，服务器仍应拒绝这次修改，原公告照常保留。轮到阿求提交，服务器确认她有权限，才会保存新时间。

以后如果换了人负责公告，网站可以把编辑权限交给接任的人。阿求仍然可以用原来的账号登录、看公告，但权限收回后，就不能再保存修改。这样换人不需要把旧账号交给下一位负责人。

## 班级群里的作业通知

课代表在群里说周五交英语作业，小陈记得老师说的是周四。他可以找课代表核对，请她在群里发一条更正。原通知和更正都看得到，其他同学也能知道交作业的日期为什么变了。

社团公告遇到写错时间，也是同样的处理办法：读者把问题告诉负责人，由负责人核对并更新。下次看到网站上的一条内容，可以留意一下谁能看、谁能改。公开给大家看，并不会把编辑权限也发给大家。

封面为授课者提供的插画。

:::

:::section{.lang-en}

The Turing Club will meet in the computer lab at four on Wednesday afternoon. Akyuu posts the announcement on the club website. Reimu reads it and adds the meeting to her calendar.

Then the lab turns out to be unavailable on Wednesday. The meeting moves to Thursday, at the same time and in the same room. Reimu tells Akyuu, who confirms the new date and updates the announcement. The next time other students open the page, they see the new schedule.

## Reading and editing the same announcement

The announcement is public, so students outside the club can read it too. Only Akyuu has permission to edit it because she looks after the announcements. Reimu can check the schedule. Akyuu can also change it and save the update.

A permission tells the website who may do a particular thing. Keeping viewing and editing separate lets the club share its plans publicly while leaving updates to the person responsible. The page still says Wednesday when Reimu tells Akyuu about the change. It shows Thursday once Akyuu saves the update.

## What the website checks after sign-in

The [previous lesson](../04-how-websites-remember-logins/) covered how a website remembers that Reimu is signed in. On the announcement page, the website recognizes her account. It still needs to check whether that account may edit this announcement.

The site can hide the Edit button from Reimu so she doesn't open a form she can't use. The server still has to check her permission when it receives a request to save a change. If the page shows her the button by mistake, the server should reject the edit and leave the announcement as it is. When Akyuu submits the new date, the server verifies her permission before saving it.

If someone else takes over the announcements, the website can give the new person permission to edit. Akyuu can still sign in with her own account and read the page. Once her edit permission is removed, she can no longer save changes. The new person gets access without needing Akyuu's account.

## A homework notice in the class chat

The class representative posts that the English homework is due on Friday. Chen remembers the teacher saying Thursday. He can ask the representative to check and post a correction. Then the class can see both messages and understand why the due date changed.

The club handles a wrong date the same way. A reader points out the issue, and the person responsible checks and updates the announcement. The next time you see something posted on a website, notice who can read it and who can change it. Opening an announcement to everyone doesn't give everyone permission to edit it.

Cover illustration supplied by the presenter.

:::
