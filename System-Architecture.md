The image below gives an abstracted overview of the components involved in this project.

![image](https://user-images.githubusercontent.com/40166342/155992925-6cb2c820-99cf-4f9f-8a32-8b334fe6374a.png)

There are three main components that interact with each other when the system is utilized by a user.
1. **Flutter Android App** (_client_)  
The frontend application is operated by the user. When starting the app (for the first time), one needs to either create an account or log in with the credentials of an existing account.
2. **Firebase Authentication Server**  
Firebase provides an authentication server that adheres to up-to-date security best practices and facilitates user authentication by integrating federated identity providers such as Google (_"Login with Google"_). If a login/signup request is valid, the server - amongst other information - returns an identity token in the form of a JSON Web Token ([JWT](https://jwt.io/)).
3. **Java Spring Backend** (_server_)  
The server receives requests via user interactions in the Android app. They are equipped with HTTP bearer tokens. Before the Spring application processes the request, the bearer token is sent to Firebase for validation - it could be expired, revoked, unrelated to the current user or plainly invalid. If the validation succeeds, the request is handled and an appropriate response sent to the client (may also be an error response if the token validation had failed).