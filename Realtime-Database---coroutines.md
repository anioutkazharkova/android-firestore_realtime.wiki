### Await single shot values
```
suspend fun DatabaseReference.awaitsSingle(): DataSnapshot? =
    suspendCancellableCoroutine { continuation ->
        val listener = object : ValueEventListener {
            override fun onCancelled(error: DatabaseError) {
                val exception = when (error.toException()) {
                    is FirebaseException -> error.toException()
                    else -> Exception("The Firebase call for reference $this was cancelled")
                }
                continuation.resumeWithException(exception)
            }

            override fun onDataChange(snapshot: DataSnapshot) {
                try {
                    continuation.resume(snapshot,{})
                } catch (exception: Exception) {
                    continuation.resumeWithException(exception)
                }
            }
        }
        continuation.invokeOnCancellation { this.removeEventListener(listener) }
        this.addListenerForSingleValueEvent(listener)
    }
```

### Listener suspended
```
fun DatabaseReference.observeValue(): Flow<DataSnapshot?> =
    callbackFlow {
        val listener = object : ValueEventListener {
            override fun onCancelled(error: DatabaseError) {
                close(error.toException())
            }

            override fun onDataChange(snapshot: DataSnapshot) {
                trySend(snapshot)
            }
        }
        addValueEventListener(listener)
        awaitClose { removeEventListener(listener) }
    }
```

### Observe as flow and parse
```
inline fun<reified T> DatabaseReference.observeData(): Flow<T?> =
        observeValue().map {
            it?.getValue(T::class.java)
        }
```
### Observe as flow and parse as List
```
inline fun<reified T> DatabaseReference.observeListData(): Flow<List<T>> =
    observeValue().map { dataset ->
        val data = mutableListOf<T>()
        dataset?.let {
            for (child in it.children) {
                child.getValue(T::class.java)?.let { item ->
                    data.add(item)
                }
            }
        }
        data
    }
```

### Sample use
```
fun listenPosts() : Flow<List<PostItem>>{
        val postReference = database?.child("posts")
        return postReference.observeListData<PostItem>()
    }
```

And in view model:
```
fun listenPosts() {
        modelScope.launch {
            PostDbRepository.instance.listenPosts().collect {
                posts.value = it.toMutableList()
            }
        }
    }
```
