This page will give details on the main website, [https://www.botprovoking.org](https://www.botprovoking.org/).


## Overview
The main 4904 website is composed of two parts, the team's main site (which is the default location of [https://www.botprovoking.org](https://www.botprovoking.org/)), and the posts site (which can be seen at [https://www.botprovoking.org/posts.html?](https://www.posts.botprovoking.org/posts.html?). This distinction is primarily important internally; generally, both parts of the main website are static, informational, and they share the same [github repository](https://github.com/RoboticsTeam4904/4904-web). While the main part of the website is used for more general and important information (such as our calendar, DFG dates, etc), the posts site serves as more of a blog (containing daily updates and other wiki articles). In order to update any part of the website, you must first have access to and clone [the repository](https://github.com/RoboticsTeam4904/4904-web).

## Posts
The posts website is written in rust and statically constructed using a template system. In order to add new posts, all you really have to do is write a [markdown file](https://guides.github.com/features/mastering-markdown/) and put it in the `posts` directory of the website repo (which you should have cloned). If you want to use any images or gifs in your post, use normal markdown syntax, and place relevant resources in the `static/posts` directory. The only non-standard thing you will have to add to your markdown file is a multiline comment at the top that contains some metadata like below:
```md
<!--
Title of the article
Datetime that the article was written in the "YYYY-MM-DD MILITARY:TIME" format (e.g. 2020-03-10 18:30)
A comma seperated list of tags for the article (e.g. Daily update, Electronics, Victory)
A short description of the article to be used as a preview
-->
```
Once you've put your conforming markdown file into the `posts` directory and any resources in the `static/posts` directory, run the repository as a rust crate to build the posts website. See the website repository's [readme](https://github.com/RoboticsTeam4904/4904-web) for how to that.

## Main
The main part of the website is written in vue and also statically constructed. 