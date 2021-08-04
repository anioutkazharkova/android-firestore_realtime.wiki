### Listen to posts
```
  fun startListenToPosts(result: (List<PostItem>) -> Unit) {
        val collection = FirebaseFirestore.getInstance().collection("posts")
        listener = collection.orderBy("timeStamp", Query.Direction.DESCENDING)
            .addSnapshotListener(MetadataChanges.INCLUDE) { data, firebaseFirestoreExceptioor ->
                if (data != null) {
                    val posts = data.toObjects(PostItem::class.java)

                    result(checkLiked(posts))
                }
            }
    }
```

### Stop Listen
```
 fun stopListening() {
        listener?.remove()
        listener = null
    }
```