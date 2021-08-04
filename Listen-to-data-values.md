### Listen to data with listeners

```
 fun startListenToPosts(completed: (Result<List<PostItem>>)->Unit) {

        postListener = object : ValueEventListener {
            override fun onDataChange(dataSnapshot: DataSnapshot) {
                // Get Post object and use the values to update the UI
                var posts: MutableList<PostItem> = mutableListOf()
                for (child in dataSnapshot.children) {
                    val post = child.getValue<PostItem>()
                    post?.let { posts.add(post) }
                    completed(Result.Success(checkLiked(posts)))
                }
            }
            override fun onCancelled(databaseError: DatabaseError) {
                completed(Result.Error(databaseError.toException()))
            }
        }
        val postReference = database?.child("posts")
        postReference?.addValueEventListener(postListener!!)
    }
```
### Listen with coroutines
```
    fun listenPosts() : Flow<List<PostItem>>{
        val postReference = database?.child("posts")
        return postReference.observeListData<PostItem>()
    }
```

Same with children nodes:
```
fun startListenToComments(postId: String, result: (Result<List<CommentItem>>) -> Unit) {
      commentListener =  object : ValueEventListener {
            override fun onDataChange(dataSnapshot: DataSnapshot) {
                // Get Post object and use the values to update the UI
                var comments: MutableList<CommentItem> = mutableListOf()
                for (child in dataSnapshot.children) {
                    val commentItem = child.getValue<CommentItem>()
                    commentItem?.let { comments.add(commentItem) }
                    result(Result.Success(comments))
                }
            }
            override fun onCancelled(databaseError: DatabaseError) {
               result(Result.Error(databaseError.toException()))
            }
        }
        val commentRef = database?.child("posts").child(postId)
            .child("comments").orderByChild("date")
        commentRef.addValueEventListener(commentListener!!)
    }
```
