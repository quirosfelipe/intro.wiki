Firebase uses collections and documents to store data. 
The following is the endpoint the app hits to allow for user authentication:

* firestore.doc(`users/${userAuth.uid}`)