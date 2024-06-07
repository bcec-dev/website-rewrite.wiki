## Latest Posts block 
In the latest wordpress, by using block editor, there is already an element block named “Latest Posts” block can be used on a page. You can specify number of posts and also the category or tag to filter:


![image](https://github.com/bcec-dev/website-rewrite/assets/1510291/1f89877e-2e1e-4bf6-85e8-01d07e1fa363)

 And in this block setting, you can choose to show full content of the post:

![image](https://github.com/bcec-dev/website-rewrite/assets/1510291/1b484547-7649-479b-9f57-47daa8b14c79)

However, there is a bug in this block that if the Post has embedded video, the video won’t be shown in this block:  There was a defect opened in 2020, but still not resolved yet: https://github.com/WordPress/gutenberg/issues/26123 .

Found a support topic in wordpress that it was suggested to use “Query Loop” block instead. It is more powerful than “Latest Posts” block, and seem there is no such issues. : https://wordpress.org/support/topic/latest-posts-block-does-not-show-embeds/   

## Query Loop block
Using “Query Loop” block, you can define how the “Posts” be displayed. Here is an example what I used: Use Row and Columns to layout the “Title”, and “Content” :

![image](https://github.com/bcec-dev/website-rewrite/assets/1510291/facd24e3-afe4-43ef-b07a-ea6f497eb8f2)

To set number of Post:

select the Query Loop block: 

select the “Display settings” button from the toolbar:

![image](https://github.com/bcec-dev/website-rewrite/assets/1510291/fde10e56-806e-450e-8993-27d4d3565df2)

![image](https://github.com/bcec-dev/website-rewrite/assets/1510291/cc85f9fa-b2b7-4d44-83b9-73f4d8b283d7)

and here is the Post which contains a title and an embedded youTube video:

![image](https://github.com/bcec-dev/website-rewrite/assets/1510291/847e65cd-23c1-44b4-91ff-0a123d592293)

