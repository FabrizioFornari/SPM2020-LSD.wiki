**Authentication** is the main step to use all the available features of this application, creating an account and associate a role to it. Of course the security of those operations is another important factor on this stage, to be sure that only authorized users have access to some information. For this we choose one of the most used and well know service in the market.

### Google Firebase

![](https://banner2.cleanpng.com/20180530/azy/kisspng-firebase-cloud-messaging-mobile-backend-as-a-servi-firebase-5b0e46d870a5a2.4474130015276622964614.jpg)

Firebase is a platform developed by Google for creating mobile and web applications, offering a large variety of services:
* Authentication — user login and identity
* Realtime Database — realtime, cloud hosted, NoSQL database
* Cloud Firestore — realtime, cloud hosted, NoSQL database
* Cloud Storage — massively scalable file storage
* Cloud Functions — “serverless”, event driven backend
* Firebase Hosting — global web hosting

**Firebase Authentication** takes care of getting your users logged in and identified. This product is essential to getting some of the other products configured properly, especially if you need to restrict access to per-user data (which is what we want).
What’s special about is that it makes easy to perform secure logins from frontend, which is incredibly difficult to implement correctly on your own, and handle the session using refreshed token, that can be passed as Authorization Bearer to backend controllers.