# Backend
I figured some things out while looking through the repo, so I thought I'd share them here.
- In the file `src/post/data.js` starting on line 7, there are fields for posts. I believe these are the attributes that define a post
- I haven't been able to find a folder/file called reply (if you do please update this), so my guess is that a reply is a type of post, but I'm not sure how a post can be pinned, but a reply cannot
- In the file `src/post/index.js`, there are a bunch of getter functions for posts, but no setter functions. I'm finding it difficult to reach the database
- There are a bunch of lines in the database folder that include the phrase `client.query` followed by SQL code. I do not doubt that this is how to interact with the database, but if we will need to interact with it in this way is unclear
- In sorting the posts/replies, I believe the following line will be useful `let replies = await socketPosts.getReplies({ uid: fooUid }, reply1.pid);`. You can find that line in action in `Test/topcs.js` on lines 331 and 332.
