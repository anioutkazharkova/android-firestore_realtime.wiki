  
### Load data with listeners
```
fun loadPost(id: String, completed: (Result<PostItem>) -> Unit) {
        val postReference = database?.child("posts")
        val child = postReference?.child(id)
        child.get().addOnSuccessListener {
            val postItem = it.getValue<PostItem>()
            completed(Result.Success(postItem!!))
        }.addOnFailureListener {
            completed(Result.Error(it))
        }
    }
```
### Use with coroutines
```
    suspend fun loadPost(id: String): PostItem? {
        val postReference = database?.child("posts")
        val child = postReference?.child(id)
        return try {
            child
                .awaitsSingle()
                ?.getValue(PostItem::class.java)
        } catch (ex: Exception) {
            //Timber.w(ex, "Cannot fetch user from database")
            null
        }
    }
```
### Create new item
```
    fun createPost(postItem: PostItem, completed: (Result<PostItem>)->Unit) {
        val currentUser = FirebaseAuthHelper.instance.currentUser
        postItem.userId = currentUser?.uid.orEmpty()
        postItem.userName = currentUser?.displayName.orEmpty()

        val postReference = database?.child("posts")
        val child = postReference?.child(postItem.uuid)
        child.setValue(postItem).addOnSuccessListener {
            completed(Result.Success(postItem))
        }.addOnFailureListener {
            completed(Result.Error(it))
        }
    }
```
### Edit/update item (whole)
```
  fun editPost(postItem: PostItem, completed: (Result<PostItem>)->Unit) {
        val currentUser = FirebaseAuthHelper.instance.currentUser
        postItem.editor = FirebaseAuthHelper.instance.currentUser?.uid.toString()

        val postReference = database?.child("posts")
        val child = postReference?.child(postItem.uuid)
        child.setValue(postItem).addOnSuccessListener {
            completed(Result.Success(postItem))
        }.addOnFailureListener {
            completed(Result.Error(it))
        }
    }
```
### Update partially
```
 postRef.updateChildren(mapOf( "likeItems" to newLikes)).addOnSuccessListener {
                onCompleted(Result.Success(true))
            }.addOnFailureListener {
                onCompleted(Result.Error(it))
            }

```

### Remove node (will be removed with all the children)
```
    fun deletePost(id: String,completed: (Result<Boolean>)->Unit) {
        val postReference = database?.child("posts")
        val child = postReference?.child(id)
        child.removeValue().addOnSuccessListener {
            completed(Result.Success(true))
        }.addOnFailureListener {
            completed(Result.Error(it))
        }
    }
```