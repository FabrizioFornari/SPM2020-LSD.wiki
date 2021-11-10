**Authentication** is the main step to use all the available features of this application, creating an account and associate a role to it. Of course the security of those operations is another important factor on this stage, to be sure that only authorized users have access to some information. For this we choose one of the most used and well know service in the market.
<br />
<br />


<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/37/Firebase_Logo.svg/1280px-Firebase_Logo.svg.png" width="500">

### `Google Firebase`

**Firebase** is a platform developed by Google for creating mobile and web applications, offering a large variety of services:
* Authentication — user login and identity
* Realtime Database — realtime, cloud hosted, NoSQL database
* Cloud Firestore — realtime, cloud hosted, NoSQL database
* Cloud Storage — massively scalable file storage
* Cloud Functions — “serverless”, event driven backend
* Firebase Hosting — global web hosting

**Firebase Authentication** takes care of getting your users logged in and identified. This product is essential to getting some of the other products configured properly, especially if you need to restrict access to per-user data (which is what we want).
What’s special about is that it makes easy to perform secure logins from frontend, which is incredibly difficult to implement correctly on your own, and handle the session using refreshed token, that can be passed as Authorization Bearer to backend controllers, as we made in this project.

In this way, with custom implemented security, we can parse the received token inside the server, get information and role of the logged user and then we can easily handle enpoints access for each request.

More info available on the following link: [firebase.google.com](https://firebase.google.com/)