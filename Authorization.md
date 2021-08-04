### Listening change of auth
```
    fun check(hasAuth: (Boolean) -> Unit) {
        auth.addAuthStateListener(object:FirebaseAuth.AuthStateListener{
            override fun onAuthStateChanged(fauth: FirebaseAuth) {
                hasAuth(fauth.currentUser != null)
            }
        })
    }
```

### Sign in user
```
    suspend fun signInWithEmail(email: String, password: String): Result<FirebaseUser?> {
        try {
            val response = auth.signInWithEmailAndPassword(email, password).await()
            return Result.Success(auth.currentUser)
        } catch (e: Exception) {
            return Result.Error(e)

        }
    }
```

### Logout
```
    fun logout() {
        auth.signOut()
    }
```

### Change user profile
```
    suspend fun changeProfile(currentUser: FirebaseUser, name: String ) {
        val request = userProfileChangeRequest {
            displayName = name
        }
       currentUser.updateProfile(request).await()
    }
```
### Create your profile
```
    suspend fun createUser(email: String, password: String):Result<AuthResult?> {
        return try{
            val data = auth
                .createUserWithEmailAndPassword(email,password)
                .await()
            return Result.Success(data)
        }catch (e : Exception){
            return Result.Error(e)
        }
    }
```

### Register user
```
    suspend fun register(name: String, email: String, password: String):Result<UserData?>{
    //1. Create user
     val createResponse = createUser(email,password)
        when(createResponse) {
            //2. Sign in
            is Result.Success<*> -> signInWithEmail(email,password).also { signinResult ->
                when(signinResult) {
                    is Result.Success<*> -> {
                        val currentUser = signinResult.data
                        if (currentUser != null && currentUser is FirebaseUser) {
                          //3. Change profile
                          changeProfile(currentUser,name)
                          val newUser = UserData(currentUser.uid, name = name,email = email)
                            try {
                                UserRepository.instance.createUser(newUser)
                                return Result.Success(newUser)
                            }
                            catch (e: java.lang.Exception) {
                                return Result.Error(e)
                            }
                        } else  {
                            return Result.Success(null)
                        }

                    }
                    is Result.Error -> {
                        return Result.Error(signinResult.exception)
                    }
                    is Result.Canceled -> {
                        return Result.Canceled(signinResult.exception)
                    }
                }
            }
            is Result.Error -> {
                return Result.Error(createResponse.exception)
            }
            is Result.Canceled -> {
                return Result.Canceled(createResponse.exception)
            }
        }
    }
```
