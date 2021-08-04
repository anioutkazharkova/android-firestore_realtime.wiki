
### Load item
```
suspend fun loadPost(id: String): PostItem? {
        val collection = FirebaseFirestore.getInstance().collection("posts")
        val document = collection.document(id)
        val data = document.get().await()
        return data.toObject(PostItem::class.java)
    }
```
### Create item
```
    suspend fun createPost(postItem: PostItem) {
        val currentUser = FirebaseAuthHelper.instance.currentUser
        postItem.userId = currentUser?.uid.orEmpty()
        postItem.userName = currentUser?.displayName.orEmpty()

        val collection = FirebaseFirestore.getInstance().collection("posts")
        val document = collection.document(postItem.uuid)
        document.set(postItem).await()
    }
```

### Edit item
```
    suspend fun editPost(postItem: PostItem) {
        postItem.editor = FirebaseAuthHelper.instance.currentUser?.uid.toString()

        val collection = FirebaseFirestore.getInstance().collection("posts")
        val document = collection.document(postItem.uuid)
        document.set(postItem).await()
    }
```
### Delete item
```
    suspend fun deletePost(id: String) {
        val collection = FirebaseFirestore.getInstance().collection("posts")
        val document = collection.document(id)
        document.delete().await()
    }
```