### Using image storage

```
    //Reguest a storage
    val storage = Firebase.storage

    suspend fun uploadImage(bytes: ByteArray): Uri? {
        //Get a reference
        val reference = storage.reference.child("image-${Date()}.jpg")
        var uploadTask = reference.putBytes(bytes)
        // use a task
        uploadTask.await()
        //process final url
        return reference.downloadUrl.await()
    }
```