### Start listen
``` 
fun startListenToComments(postId: String, result: (List<CommentItem>) -> Unit) {
        val collection = FirebaseFirestore.getInstance().collection("posts").document(postId)
            .collection("comments")
        commentListener = collection.orderBy("date", Query.Direction.DESCENDING)
            .addSnapshotListener(MetadataChanges.INCLUDE) { data, firebaseFirestoreExceptioor ->
                if (data != null) {
                    val comments = data.toObjects(CommentItem::class.java)
                    result(comments)
                }
            }
    }
```
### Stop listen
```
    fun stopCommentListening() {
        commentListener?.remove()
        commentListener = null
    }
```
### Send element (create)
```
    suspend fun sendComment(commentItem: CommentItem) {
        val currentUser = FirebaseAuthHelper.instance.currentUser
        commentItem.userId = currentUser?.uid.orEmpty()
        commentItem.userName = currentUser?.displayName.orEmpty()
        val collection =
            FirebaseFirestore.getInstance().collection("posts").document(commentItem.postId)
                .collection("comments")

        val document = collection.document(commentItem.uuid)
        document.set(commentItem).await()
    }
```