# 用 Claude 读 Business Insider：每天一份只跟你有关的 Top 10

Business Insider（下面简称 BI）一天发几十上百篇文章，大部分跟你没关系。这份教程教你让 Claude 每天早上替你读一遍，只挑出跟你的工作、投资、兴趣有关的最多 10 条，写成一份中文简报。

设置一次大约 15 分钟，之后每天自动跑。

## 先回答最常被问的问题：怎么给 Claude access？

**不是把 BI 的账号密码给 Claude，也不是让 Claude 去开 BI 网站。** 是让 Claude 读你邮箱里的 BI newsletter。

原因是 BI 网站不让 Claude 读：

- BI 的 `robots.txt` 明确屏蔽了 Anthropic 的爬虫，Claude 的联网搜索和网页抓取读不了 BI 的文章。
- 用 Claude 桌面 app 的内置浏览器可以打开 BI，但每读一页都要你手动点一次批准，没有「始终允许」。定时任务跑的时候没人点，结果就是空的。

邮箱这条路是通的。BI 每天会把当天的重点文章发成 newsletter，邮件正文里有标题、摘要和原文链接。Claude 通过 Gmail 连接器读这些邮件，全程不碰 BI 网站，也不需要你的 BI 密码。

整条链路是这样的：

```
BI newsletter  →  收信邮箱  →  Google Group  →  每个人的 Gmail  →  各自的 Claude  →  各自的 Top 10
```

只有你一个人用的话，中间的 Google Group 可以省掉，newsletter 直接进你的 Gmail 就行。

## 需要准备什么

| 东西 | 说明 |
|---|---|
| Claude 付费账号 | 需要能用连接器（Connectors）和定时任务的套餐，以你 Claude 设置页里显示的为准 |
| Claude 桌面 app | Mac 或 Windows。定时任务在桌面 app 里跑 |
| 一个 Gmail 邮箱 | 用来收 BI newsletter |
| BI newsletter | 在 BI 网站的 newsletter 页面勾选订阅，主力是每天一封的「Business Insider Today」 |

## 第一步：让 BI newsletter 进你的 Gmail

1. 登录 BI，打开 newsletter 设置页，勾选你想收的 newsletter。至少订「Business Insider Today」，它每天一封，包含头条、Markets / Tech / Business 各三条和其他新闻。
2. 等第二天，在收信邮箱里搜 `from:businessinsider.com`，确认收到了。

只有你一个人用，而且收信邮箱就是你连 Claude 的那个 Gmail，这一步到这里就完了，直接看第二步。

### 几个人一起看：用 Google Group 分发

几个人想各自用自己的 Claude 读同一份 newsletter 时，不要给每个人单独设转发。建一个 Google Group，收信邮箱只转发给群组地址，群组再发给所有成员。以后加人减人只动群组，转发规则不用改。

下面的操作由管收信邮箱的那个人做一次。

界面语言是英文的话，按括号里的英文名字找按钮。

**1. 建群组**

用收信邮箱的 Google 账号登录 [groups.google.com](https://groups.google.com) → 创建群组（Create group），得到一个 `你的群组@googlegroups.com` 地址。

**2. 允许群组收外部邮件**

打开群组 → 左边栏点「群组设置」（Group settings）→「常规」（General）。这个页面很长，一直往下滚，找到下面几行：

| 设置项 | 改成 | 为什么 |
|---|---|---|
| 谁可以发帖（Who can post） | 网络上的任何人（Anyone on the web） | 转发来的邮件发件人是 BI，不是群成员。不改会被拒收，这一项必须改 |
| 谁可以加入（Who can join group） | 仅受邀用户（Invited users only） | 不让陌生人进来 |
| 谁可以查看对话（Who can view conversations） | 群组成员（Group members） | 同上 |

滚到页面最底下点「保存更改」（Save changes）。

**3. 把收信邮箱自己设成「不接收邮件」**

左边栏点「成员」（Members）。收信邮箱是群主，本身就在列表里。在它那一行的「订阅」（Subscription）一列，把「每封邮件」（Each email）改成「不接收邮件」（No email）。改完自动保存。

不改的话，转出去的邮件会绕一圈回到收信邮箱自己这里。

**4. 加成员**

还是在「成员」页，点「添加成员」（Add members），填每个人的 Gmail。订阅方式保持「每封邮件」（Each email）。

**5. 在收信邮箱里添加转发地址**

打开收信邮箱的 Gmail：

1. 右上角齿轮 →「查看所有设置」（See all settings）→「转发和 POP/IMAP」（Forwarding and POP/IMAP）标签。
2. 点「添加转发地址」（Add a forwarding address），填群组地址，一路点 Next → Proceed → OK。

Gmail 会给群组发一封确认邮件，需要有人点里面的链接。两种办法都行：

- **自己点**：回到 Google Groups 的群组页面，点左边的「对话」（Conversations）。如果左边显示数字 1 但右边是空的，刷新一下页面。点开那封标题带 Gmail Forwarding Confirmation 的邮件，点里面的长链接，再点 Confirm。
- **让成员点**：已经在群里的成员邮箱里也会收到同一封邮件，任何一个人点链接都算数。

对话里没有这封邮件的话，看一眼它下面的「待处理」（Pending），有就勾选并点 Approve。两处都没有，多半是第 2 步的发帖权限没保存成功。

**6. 建过滤器**

还是在 Gmail 的设置页：

1. 点「过滤器和屏蔽的地址」（Filters and Blocked Addresses）标签 →「创建新过滤器」（Create a new filter）。
2. 在第一栏「发件人」（From）里填 BI 发 newsletter 的地址，其他栏留空：

   ```
   newsletter@email.businessinsider.com
   ```

3. 点右下角「创建过滤器」（Create filter），不是蓝色的 Search。
4. 勾选「转发给」（Forward it to:），在旁边的下拉框里选群组地址。下拉框里没有群组地址，说明第 5 步的确认还没完成。
5. 再点一次「创建过滤器」（Create filter）。

建好后，过滤器列表里会多出这样一条：

```
Matches: from:(newsletter@email.businessinsider.com)
Do this: Forward to 你的群组@googlegroups.com
```

**不要只填域名 `businessinsider.com`。** BI 的账号邮件（购买确认、订阅变更、促销）是从 `subscriptions@` 开头的地址发的，只填域名会把这些也转给群里所有人。填上面这个完整地址，就只转 newsletter。

建完后回到「转发和 POP/IMAP」标签检查一下：最上面的「转发」（Forwarding）那一栏不应该选中群组地址。那个开关是转发**所有**来信的，添加转发地址时不会自动打开，但值得确认一眼。

过滤器只对新邮件生效。BI Today 一般在美西时间凌晨 3:30 左右发，第二天早上让一个成员看看邮箱，就知道通没通。

**成员这边要知道的两件事**

- 经过群组转发后，邮件的发件人可能被改写成「Business Insider via 群组名」，地址变成群组地址。所以成员在 Gmail 里搜邮件时，用下面这个两种情况都能搜到的条件：

  ```
  {from:businessinsider.com list:你的群组@googlegroups.com} newer_than:2d
  ```

- 邮件里带着订阅账号的管理链接。不要点退订，否则所有人都收不到。

群组地址不要外传。因为开了「任何人可发帖」，地址泄露出去会收到垃圾邮件。

## 第二步：把 Gmail 连到 Claude

1. 打开 Claude（桌面 app 或 claude.ai）→ 设置 → 连接器（Connectors）。
2. 找到 Gmail，点连接，用收 newsletter 的那个 Google 账号登录并授权。
3. 新开一个对话测一下：

   > 在我的 Gmail 里搜 `from:businessinsider.com newer_than:2d`，告诉我搜到几封、标题分别是什么。

   通过 Google Group 收信的，把搜索条件换成 `{from:businessinsider.com list:你的群组@googlegroups.com} newer_than:2d`。

能列出邮件标题，access 就算通了。

## 第三步：告诉 Claude 你是谁、关心什么

简报好不好用，全看这一步。Claude 不知道你是谁，就只能给你一份大路货的头条。你要写清楚三件事：

- **你是做什么的**：行业、岗位、现在在忙的事。
- **你关心什么**：越具体越好。「关心科技」没用，「关心 AI 公司的招聘和裁员，因为我在找 ML 岗位」才有用。
- **你不要什么**：比如娱乐、名人八卦、生活方式。这一条能挡掉一半噪音。

仓库里的 [prompt-template.md](prompt-template.md) 是一份可以直接用的模板，把里面【】括起来的部分换成你自己的情况就行。

先手动跑一次：把改好的模板整段贴给 Claude，看出来的 10 条对不对胃口。不对就直接告诉它哪里不对（「第 3、7 条我不关心，这类以后不要」），然后把这条规则补进模板里。一般调两三轮就稳了。

## 第四步：设成每天自动跑

在 Claude 桌面 app 里对 Claude 说：

> 帮我建一个定时任务，每天早上 7:30 跑，内容是下面这段：
> （贴上你调好的模板）

Claude 会建好任务，你批准一下。之后可以在桌面 app 的定时任务列表里看到它，随时改时间、改内容、手动点一次立即运行。

两点注意：

- 定时任务要电脑开着、Claude 桌面 app 开着才会跑。电脑休眠时错过的那次，一般会在下次打开 app 后补跑。
- BI Today 通常在美西时间凌晨 3:30 左右到，任务时间定在那之后。

不想设定时任务也可以：每天自己打开 Claude，把模板贴进去跑一次，效果一样。

## 拿到手的简报长什么样

模板默认输出这几块：

- **一眼看完**：一张表，每条新闻一行，写明分类、跟你的关系、相关度几颗星。
- **今日三句话**：今天对你最重要的信号。
- **详细**：每条的原文链接、关键事实和数字、跟你的关系、可以做什么。
- **落选但值得一扫**：最多 3 条，只有标题和链接。

看到想细读的，点原文链接，用你自己的 BI 账号在浏览器里读全文。

## 局限，先说清楚

- **Claude 读到的是 newsletter，不是全文。** 邮件里有标题、摘要和链接，够它判断「这条跟你有没有关系」，但细节不全。模板里要求它只写邮件里有的事实，邮件只给了标题的就照实说只有标题，不许编。
- **newsletter 没收录的文章，Claude 看不到。** BI Today 覆盖的是当天编辑挑过的重点，不是全站。想覆盖更多，就多订几个垂直 newsletter。
- **偶尔想让 Claude 读某一篇全文**：可以在桌面 app 的内置浏览器里让它打开那篇文章，你点一次批准。只适合偶尔用，不适合自动化。

## 隐私和安全

- 不要把 BI 的密码发给 Claude，这套流程用不到。
- 模板里写了「Gmail 只读不改」：不标已读、不归档、不删除、不回复、不点退订。建议保留这一句。
- Gmail 连接器能读到整个邮箱。介意的话，专门开一个只收 newsletter 的 Gmail 来连。

## 同样的办法也能用在别的媒体上

任何发 newsletter 的付费媒体都可以照这个流程来：把搜索条件里的 `from:businessinsider.com` 换成对应的发件域名，把模板里的媒体名换掉。订了好几家的话，可以每家一个任务，再加一个任务把几份简报合起来对比着看。
