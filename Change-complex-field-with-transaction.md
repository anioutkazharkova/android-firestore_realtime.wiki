### Update just specific field

```
fun changeLike(postItem: PostItem, onCompleted: (Result<Boolean>) -> Unit) {
        val currentUser = FirebaseAuthHelper.instance.currentUser
        val document = FirebaseFirestore.getInstance().collection("posts").document(postItem.uuid)
        if (currentUser != null) {
            // Prepare you date to be updated
            FirebaseFirestore.getInstance().runTransaction { transition ->
                //update specific fields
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