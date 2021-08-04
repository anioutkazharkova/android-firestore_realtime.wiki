### Use transaction to update specific field
```
 fun changeLike(postItem: PostItem, onCompleted: (Result<Boolean>) -> Unit) {
        val currentUser = FirebaseAuthHelper.instance.currentUser
        val postRef = database?.child("posts").child(postItem.uuid)
       
        // Need to setup all data first

        if (currentUser != null) {
            val needLike = postItem.likeItems.filter {
                it.userId == currentUser.uid
            }.count() == 0
            val like = LikeItem()
            like.postId = postItem.uuid
            like.userId = currentUser.uid
            var newLikes = arrayListOf<LikeItem>()
            newLikes.addAll(postItem.likeItems)
            if (needLike) {
                newLikes.add(like)
            } else {
                newLikes = newLikes.filter{it.userId != like.userId} as ArrayList<LikeItem>
            }

         
           // In Realtime Database transactions are connected with writing. You cannot change separated field without rewrite whole node
           postRef.runTransaction(object :Transaction.Handler {
                override fun doTransaction(currentData: MutableData): Transaction.Result {
                    val p = currentData.getValue(PostItem::class.java)
                        ?: return Transaction.success(currentData)
                    p.likeItems = newLikes
                    currentData.value = p
                    return Transaction.success(currentData)
                }

                override fun onComplete(
                    error: DatabaseError?,
                    committed: Boolean,
                    currentData: DataSnapshot?
                ) {
                    if (error != null) {
                        onCompleted(Result.Error(error.toException()))
                    } else {
                        onCompleted(Result.Success(true))
                    }
                }

            })
        }
    }
```

If you need update your data, use:

```
postRef.updateChildren(mapOf( "likeItems" to newLikes)).addOnSuccessListener {
                onCompleted(Result.Success(true))
            }.addOnFailureListener {
                onCompleted(Result.Error(it))
            }
```

