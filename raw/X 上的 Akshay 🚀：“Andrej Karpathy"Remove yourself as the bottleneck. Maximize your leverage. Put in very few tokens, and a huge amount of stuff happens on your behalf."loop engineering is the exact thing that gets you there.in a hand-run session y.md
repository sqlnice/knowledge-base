---
title: "X 上的 Akshay 🚀：“Andrej Karpathy:\"Remove yourself as the bottleneck. Maximize your leverage. Put in very few tokens, and a huge amount of stuff happens on your behalf.\"loop engineering is the exact thing that gets you there.in a hand-run session you do two things. you decide what the agent https://t.co/fUN4G1d6NQ”"
source: "https://x.com/akshay_pachaar/status/2069769689560187027?referrer=grok-com"
author:
published: 2026-06-23
created: 2026-07-02
description:
tags:
  - "clippings"
---
## 帖子

## 对话[Akshay](https://x.com/akshay_pachaar)[@akshay\_pachaar](https://x.com/akshay_pachaar)

点击 订阅 到 akshay\_pachaar

Andrej Karpathy: "Remove yourself as the bottleneck. Maximize your leverage. Put in very few tokens, and a huge amount of stuff happens on your behalf." loop engineering is the exact thing that gets you there. in a hand-run session you do two things. you decide what the agent runs next, and you check its output before the next step. both are manual, and both are the ceiling on how far the agent gets without you. loop engineering moves both steps into the system. the diagram below shows the operating structure that surrounds the loop: → a trigger decides what to run, whether that's a message, an event, or a schedule, so the agent starts without you there to kick it off. → the loop is the maker that produces the work, thinking, acting, and observing until it's done or the brakes stop it. → a separate checker grades the output, because a model grading its own work justifies what it already did instead of catching where it failed. the checker's findings return to the maker as the next instruction, and the cycle repeats until nothing is left to fix. → state lives on disk, not in context, since the model forgets everything between runs. an MD file or a knowledge graph holds what's done and what's still open, so a loop can pick up again days later. for that state layer, Zep's Graphiti is a clean open-source option, a temporal knowledge graph that invalidates stale facts and returns context through vector, full-text, and graph search in one call. repo: [github.com/getzep/graphiti](https://t.co/8CboBlWffX) two things decide whether an unattended loop holds up. the exit has to be set before the loop runs, not while it's running. a loop with no stop condition burns tokens, and the cost climbs fast once sub-agents and long runs stack up. a clean exit reads like "all tests pass and lint is clean, stop after two passes." and the checker only catches failures inside a run. the harness around the loop, the prompts, tools, and checks wrapped around the model, still drifts and breaks in production as models change. catching that needs observability on every run, not a green checkmark. Comet's Opik is built for that layer, an open-source tool that traces every call and turns a failing production trace into a regression test so the same break can't recur. repo: [github.com/comet-ml/opik](https://t.co/Qxk9BHZBlx) your job stops being the hands inside the loop. it becomes designing the machine that runs without you, then watching the traces closely enough to trust it. the model is becoming a commodity. the loop around it is where the real engineering lives now. I wrote the full breakdown. the article is quoted below. stay tuned for more on this!

<video aria-label="嵌入式视频" src="https://video.twimg.com/tweet_video/HLlMjs1aMAA_roa.mp4" type="video/mp4" controls=""></video>

GIF

引用

Akshay

@akshay\_pachaar

6月23日

![文章封面图片](https://pbs.twimg.com/media/HLb2P3ta4AAwPri?format=jpg&name=small)

Loop Engineering Clearly Explained

Half your feed is suddenly saying the same thing. Stop prompting your agents, start engineering loops. Boris Cherny, the person who built Claude Code, said it plainly: "I don't prompt Claude anymore....

[下午9:08 · 2026年6月24日](https://x.com/akshay_pachaar/status/2069769689560187027)

[

44万

查看](https://x.com/akshay_pachaar/status/2069769689560187027/analytics)

[查看引用](https://x.com/akshay_pachaar/status/2069769689560187027/quotes)

[![时七](https://pbs.twimg.com/profile_images/2029741047866347523/_oe0Uy___normal.jpg)](https://x.com/u1KfWSmlVeCzPvI)

发布你的回复[Min Choi](https://x.com/minchoi)[@minchoi](https://x.com/minchoi)

[6月24日](https://x.com/minchoi/status/2069770056066818314)

really good stuff[5,120](https://x.com/minchoi/status/2069770056066818314/analytics)[Akshay](https://x.com/akshay_pachaar)[@akshay\_pachaar](https://x.com/akshay_pachaar)

[6月24日](https://x.com/akshay_pachaar/status/2069776753460162735)

Cheers:)[3,927](https://x.com/akshay_pachaar/status/2069776753460162735/analytics)[Argona](https://x.com/Argona0x)[@Argona0x](https://x.com/Argona0x)

[6月25日](https://x.com/Argona0x/status/2069881990883483830)

will check repos akshay, thank you[1,409](https://x.com/Argona0x/status/2069881990883483830/analytics)[artienceグループ](https://x.com/artiencegroup)[@artiencegroup](https://x.com/artiencegroup)

广告

私たちは、化学の会社です。だけどもう ものづくりの会社ではありません。 アートとサイエンスの化学反応で 心動かす価値を追い求めていきます。 世界に、美しい解を。

<video aria-label="嵌入式视频" controls=""><source type="video/mp4" src="blob:https://x.com/f4bbbf7d-fc3a-4ad2-8755-7ed68a54154d"></video>

0:00 / 0:16

双语字幕

[立即升级会员](https://immersivetranslate.com/auth/pricing/?utm_source=extension&utm_medium=extension&utm_campaign=no_subtitle_quick_button) 可无限制观看所有已生成 AI字幕 的视频，每月还可翻译 1000 分钟新视频

![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAhCAMAAACP+FljAAAAM1BMVEUAAAD///////////////////////////////////////////////////////////////+3leKCAAAAEHRSTlMAIL+QQO+f3xDPMIB/YHBQT60aqwAAAOlJREFUOMutk4uOhCAMRVukgK/x/P/Xrq6uHTDsZpM5MYbmlkubgnycafL1kJ76AssdZJMHgJUfM9BWj4wj8VqPkDepGRj2Tw4CB2fg7Nsj4cr9JlR6ASnGWcSWYYxSsREO7/WMFCapSbxEXve5ltseDD06Mb3y6wo1XTUnSCotZTGY5W5g0aec9N0sr+JohlB1pAGy9xBu2VkzwRNuQyeGt4TpOEIbmayVYVukzUXe0dlHt7Syb0uyM7hZgxpx/2NROgznsJL0WM9xb9KjYEWgSJdAjIw91S+t07n2fYoB8hszzH8+3n/yBfqyCgkfyi+kAAAAAElFTkSuQmCC)

![](data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTQuMDc4OTcgOS4xNjY2N0MzLjc3OTgxIDkuMTY2NjcgMy41MjUyMiA5LjA2MDE0IDMuMzE1MjIgOC44NDcwOEMzLjEwNTA4IDguNjM0MDMgMy4wMDAwMiA4LjM3Nzk5IDMuMDAwMDIgOC4wNzg5NkMzLjAwMDAyIDcuNzc5NzkgMy4xMDY1NCA3LjUyNTIxIDMuMzE5NiA3LjMxNTIxQzMuNTMyNjUgNy4xMDUwNyAzLjc4ODcgNyA0LjA4NzcyIDdDNC4zODY4OSA3IDQuNjQxNTQgNy4xMDY1MyA0Ljg1MTY4IDcuMzE5NThDNS4wNjE2OCA3LjUzMjY0IDUuMTY2NjggNy43ODg2OCA1LjE2NjY4IDguMDg3NzFDNS4xNjY2OCA4LjM4Njg3IDUuMDYwMTUgOC42NDE0NiA0Ljg0NzEgOC44NTE0NkM0LjYzNDE4IDkuMDYxNiA0LjM3ODE0IDkuMTY2NjcgNC4wNzg5NyA5LjE2NjY3Wk04LjM4NjY4IDkuMTY2NjdDOC4wODc1MiA5LjE2NjY3IDcuODMyOTMgOS4wNjAxNCA3LjYyMjkzIDguODQ3MDhDNy40MTI3OSA4LjYzNDAzIDcuMzA3NzIgOC4zNzc5OSA3LjMwNzcyIDguMDc4OTZDNy4zMDc3MiA3Ljc3OTc5IDcuNDE0MjUgNy41MjUyMSA3LjYyNzMxIDcuMzE1MjFDNy44NDAzNiA3LjEwNTA3IDguMDk2NCA3IDguMzk1NDMgN0M4LjY5NDYgNyA4Ljk0OTE4IDcuMTA2NTMgOS4xNTkxOCA3LjMxOTU4QzkuMzY5MzIgNy41MzI2NCA5LjQ3NDM5IDcuNzg4NjggOS40NzQzOSA4LjA4NzcxQzkuNDc0MzkgOC4zODY4NyA5LjM2Nzg2IDguNjQxNDYgOS4xNTQ4MSA4Ljg1MTQ2QzguOTQxNzUgOS4wNjE2IDguNjg1NzEgOS4xNjY2NyA4LjM4NjY4IDkuMTY2NjdaTTEyLjY5NDQgOS4xNjY2N0MxMi4zOTUyIDkuMTY2NjcgMTIuMTQwNiA5LjA2MDE0IDExLjkzMDQgOC44NDcwOEMxMS43MjA0IDguNjM0MDMgMTEuNjE1NCA4LjM3Nzk5IDExLjYxNTQgOC4wNzg5NkMxMS42MTU0IDcuNzc5NzkgMTEuNzIyIDcuNTI1MjEgMTEuOTM1IDcuMzE1MjFDMTIuMTQ3OSA3LjEwNTA3IDEyLjQwNCA3IDEyLjcwMzEgN0MxMy4wMDIzIDcgMTMuMjU2OSA3LjEwNjUzIDEzLjQ2NjkgNy4zMTk1OEMxMy42NzcgNy41MzI2NCAxMy43ODIxIDcuNzg4NjggMTMuNzgyMSA4LjA4NzcxQzEzLjc4MjEgOC4zODY4NyAxMy42NzU2IDguNjQxNDYgMTMuNDYyNSA4Ljg1MTQ2QzEzLjI0OTUgOS4wNjE2IDEyLjk5MzQgOS4xNjY2NyAxMi42OTQ0IDkuMTY2NjdaIiBmaWxsPSJ3aGl0ZSIvPgo8L3N2Zz4K)

![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAhCAYAAAC4JqlRAAAACXBIWXMAABYlAAAWJQFJUiTwAAAAAXNSR0IArs4c6QAAAARnQU1BAACxjwv8YQUAAAF6SURBVHgB7VZtkYQwDI0EJCDhJFQCEnBwOKAOWAfg4CSchJNQCSsh1+yGIXRJKD3u1/JmOgMhycsXbQEuXLjwz0DEz7hqOAPRURVXF9dXXAEXBJa1kiw+9/z9B/4CJiZnd0F6Z2IZCOGWkJPeB5QiGjtBQs48yRS97mzyXmZGlThg8yDPsclx5ApsiLzm6vVwBMJRwI0JxmUYxzm4rbKLADA7iKjY7JBLp5NGnujPw+v2yKVzp+hkkwsbJ3QqK4CRFb3yvbXIOYFGsb2x7ghG9o/Sgx7gZJBXXJ1Rsa3M6rKTufeV4qTZImeZMzOEVftqMDIkDIaTF3KWjyxvd+zUAOcyqROrlJ0yH6zqieoE3DuYcD2xtUEu/xjVeaLXQA7wud8T/BY5yxouO61OyVySezgCNAYu097h0k4PJSgh57kYRGs8lEDp+TeK/T/Rd7i+MwTMPMS0AKak5x2uLyQzScDXi4rH0mM4CaJO3/G5HWtXsu4U4gsX3gq/vOH2NobgJXcAAAAASUVORK5CYII=)

![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAhBAMAAABKCLRiAAAAIVBMVEUAAAD////////////////////////////////////////PIev5AAAACnRSTlMA3yCfgO8wYHAQZqjsxgAAAHZJREFUKM9joCVgFKCxQHp5EURAHcgAAalVyyECVauWggWWurhBBFJcosACCxkY2BIYBdgSgIphAlPDGAVSg5AEWJYmikU5IAkweIWGLmFAFmBZtcoBSQCkBKgARYDFAVkADGgtoAQHEIFVSAAs0GwMBxZkxSkAgCMnSlrtVzsAAAAASUVORK5CYII=)

![](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACAAAAAhCAMAAACP+FljAAAANlBMVEUAAAD////////////////////////////////////////////////////////////////////xY8b8AAAAEXRSTlMA358gQHDvvxCAYJBQoM+vMJFLxksAAAEESURBVDjLzZPNdoQgDIUJ+UNwdO77v2wFlGqd6aKLnvlWIeeaXBMIn4bGhr4VYOe9gHiDXgl4TiEIqMaEHELKfBFEkDqw1ngBXA0eTmQYAJd+EgJgkJOAIOzT93nyZ+03UMRwY8X4ggm7o6Qx5iNrlvawYOFDuUHcxT5KCIHmbqWIPECptjXYPHo8momM2AvWWT9QUhjMmFpOWsGmm5DPc3glmMMglZZTlD7V3NSRRwODadURokgBtSSB5JgbPN1/kxeUo4MZH2Zi1N08V+UosYYbEXpZ1vO6LG7LGggMGKbE27pzOOEwdWDpa4Qr/Vgw51THRXu/zfjMv1zav1/78XD+ly+y0Qt58+Tj8AAAAABJRU5ErkJggg==)

[来自 artiencegroup.com](https://www.artiencegroup.com/ja/column/beautiful-value/?twclid=2c8ek8moxh2z3j5acedyuisj7n)[3,909万](https://x.com/artiencegroup/status/1912384674351182185/analytics)

## 当前趋势

## 有什么新鲜事

新作TVアニメ、バンドリ！ ゆめ∞みた

本日23時から初回一挙3話放送&配信開始！

Promoted by バンドリ！ BanG Dream! 公式

日本 的趋势

#吉野家ドラクエウォーク

日本 的趋势

ベルギー

演员 趋势

佐藤二朗[显示更多](https://x.com/explore/tabs/for-you)