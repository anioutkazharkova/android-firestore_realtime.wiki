### Update just specific field

```
fun changeLike(postItem: PostItem, onCompleted: (Result<Boolean>) -> Unit) {
        val currentUser = FirebaseAuthHelper.instance.currentUser
        val document = FirebaseFirestore.getInstance().collection("posts").document(postItem.uuid)
        if (currentUser != null) {
            val needLike = postItem.likeItems.filter {
                it.userId == currentUser.uid
            }.count() == 0
            val like = LikeItem()
            like.postId = postItem.uuid
            like.userId = currentUser.uid
            var newLikes = postItem.likeItems
            if (needLike) {
                newLikes.add(like)
            } else {
                newLikes.remove(like)
            }
            FirebaseFirestore.getInstance().runTransaction { transition ->
                transition.update(document, "likeItems", newLikes)
                newLikes
            }.addOnSuccessListener { result ->
                onCompleted(Result.Success(true))
            }.addOnFailureListener { e ->
                onCompleted(Result.Error(e))
            }

        }
    }
```