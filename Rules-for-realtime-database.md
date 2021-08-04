### Rules Realtime Database

#### All access
```
  "rules": {
     ".write": true,
      ".read": true,
}
```

#### Only auth
```

  "rules": {
     ".write": "auth != null",
      ".read": "auth != null",
}
```

#### Anyone auth can create post, only author can edit. Likes and comments avaialable for everyone
```
{
  "rules": {
     //".write": "auth != null",
      ".read": "auth != null",
    "posts": {
      //".write": "auth != null",
      "$post": {
         "likeItems": {
         ".write": "auth != null"
       },
       "comments": {
          ".write": "auth != null"
       },
       ".write": "newData.child('userId').val() === auth.uid || data.child('userId').val() === auth.uid",
      }
    },
      "users": {
      ".write": "auth != null",
    }
  },
    
}
```