`doc.id`で取得可能
```JavaScript
.then((snapshot) => {
    console.log(Object.keys(snapshot));
    snapshot.forEach((doc) => {
        //if (doc.exists && doc.id ) {
        console.log(doc.id);
        if (doc.exists) {
            resolve(doc);
        }
    });
});
```

## Table Join
```JavaScript
let users = {} ;
let loadedPosts = {};
db.collection('users').get().then((results) => {
  results.forEach((doc) => {
    users[doc.id] = doc.data();
  });
  posts = db.collection('posts').orderBy('timestamp', 'desc').limit(3);
  posts.get().then((docSnaps) => {
    docSnaps.forEach((doc) => {
    loadedPosts[doc.id] = doc.data();
    loadedPosts[doc.id].userName = users[doc.data().uid].name;
  });
}); 
```