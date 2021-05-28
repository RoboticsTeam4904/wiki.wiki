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
The main part of the website is written in [Vue](https://vuejs.org/) and also statically constructed. If you've never used Vue before, don't worry. The majority of edits can be done by simply editing the html in .vue files in the `src` and `src/components` directories of the website repository. If you know basic html, you should be fine. To build this part of the website, follow the instructions in the website repository's [readme](https://github.com/RoboticsTeam4904/4904-web). 

## Infrastructure
Once you've built both the posts and main part of the website, you will need to host the generated html, etc. All the files that you need to host should be located in the `dist` directory. As of the writing of this article, we currently host the website using AWS. Specifically, we use an S3 Bucket because the site can be completely statically hosted. To upload, remove, and replace the files that are being hosted at [https://www.botprovoking.org/posts.html?](https://www.posts.botprovoking.org/posts.html?), edit the AWS bucket. To do so, first, sign in as an IAM user at [https://aws.amazon.com/](https://aws.amazon.com/) as shown below. The credentials for this account should be known by current members on the team.
<img src="https://github.com/RoboticsTeam4904/wiki/blob/master/aws-tutorial/account.png" width="800"/> <img src="https://github.com/RoboticsTeam4904/wiki/blob/master/aws-tutorial/login.png" width="800"/>

Once you've logged in, navigate to the S3 service:

<img src="https://github.com/RoboticsTeam4904/wiki/blob/master/aws-tutorial/main%20page.png" width="800"/> <img src="https://github.com/RoboticsTeam4904/wiki/blob/master/aws-tutorial/services.png" width="800"/>

From here, enter into the `prov-web-core` bucket:

<img src="https://github.com/RoboticsTeam4904/wiki/blob/master/aws-tutorial/buckets.png" width="800"/> <img src="https://github.com/RoboticsTeam4904/wiki/blob/master/aws-tutorial/prov-web-core.png" width="800"/>

Now, just use the UI to add and delete files. If you want, you can copy all of the contents of the `dist` directory from the website repo into this bucket. When uploading files, always make sure you've set their visibility to public (this can also be done to already uploaded files using the `actions` button). It might take a little bit before [https://www.botprovoking.org/posts.html?](https://www.posts.botprovoking.org/posts.html?) updates with the new files you've uploaded, so be patient.