## What is a Secret Santa?

A Secrete Santa is someone who has been tasked with getting you a gift. Typically this is part of an event where a group of friends get each other gifts, and then exchange the gifts during a party that is close to the holidays. 


## What does this app do?

The app is meant to serve as an facilitator for those who want to organize a secret santa event. As in, it will do the following:

- Organize the event: As in, it will convey when the gift giving session.
- Orchestrate who is the secret santa and who is the gift receiver.
- Give Secret Santas the option to buy digital gifts (eCards, vouchers, etc).
- Create a gift giving session: The secret santas can deliver their gifts to the recipients. 
- It will allow users to create accounts. This in turn will require the app to authenticate and authorize users.

## What are the relationships between users, gifts and gift giving sessions?
![secret_sant_db_diagram](https://github.com/mdwiltfong/secret-santa/assets/76107997/737e7574-f8ad-4119-8a01-64d4dcba05fe)

## Technology Stack

1. Vite (React + TS) on the FrontEnd
2. Redux for state management
3. Express + TS For the server
4. PostgreSQL with Prisma as the ORM

## Authentication Strategy

### How are we going to authenticate and authorize users? 

This project will use JSON Web Tokens (JWTs) to authenticate users. You can find the general authentication flow below.  

![image](https://github.com/mdwiltfong/secret-santa/assets/76107997/9ec90321-d15c-48d2-8f15-28fb3c179860)

Step by step explanation: 
1. User logs in with their credentials. Server will validate these credentials by hashing them, and then comparing it to the stored hash. 
2. If the hashes match, a JWT token is issued to the client. The JWT will have a payload that describes the user and what they have access to. 
3. The client will store the token. This can be stored in a cookie or in local storage. 
4. Now that the client has the token, it will attach that token in any subsequent requests. This way, we make sure the client is only getting access to protected resources that they should have access too. 
5. The server will verify the request based on the passed in token

### What is a JWT? 

A JWT is essentially a token (you can think of it as a string), that contains three parts: 
1. Header
2. Payload
3. Signature

The header contains meta data about the token. Such as the type of token, and how it was algorithmically signed. The payload contains the actual information about the user that will be passed to the frontend. The signature is based on the header, the payload, a secret only known to the server. 

### Downfalls of using JWT

- As the app scales, more information about the user will have to be stored in the token. That could lead to performance issues.
- Vulnerable to attacks associated with poor signing keys or transfering the token over insecure connections.

### How Secret Santa uses JWTs

Users can register for an account at `/auth/register`. This route requires an email, and password. Successful registrations will have return with an HTTP status of 200 and a cookie containing a token which will be needed to send requests to private resources. 

The token is a JWT. It will have the following shape: 
```
{
      email: userDetails.getUserEmail(),
      firstName: userDetails.getUserFirstName(),
      lastName: userDetails.getUserLastName(),
      sessions: userDetails.getSessions(),
      gifts: userDetails.getGifts(),
    }
```
In the event a user wants to login with a pre-existing account, they can do so through `/auth/login`. By providing their username and password they will receive a cookie with the required token. 

When entering someones email to add them to a Session, an email from SendGrid will be sent to them with a URL containing a JWT token. This JWT token will authenticate them into the app when they click on it, but before they can interact with a Session they will need to finish setting up their account. Such as, providing their first name, last name, and password. Essentially the admin of a Session is initiating the onboarding of a user, while the user will have to finish. In the event that an admin of a Session is adding someone that already has an account, the JWT will contain this information in it, and the user can be bee-lined to the session when they click on it.


## How to Contribute

First, fork the repository. Afterwards, clone the fork into your local dev environment. You should then make a new branch that will contain all your suggested changes. Make commits to this branch. When the branch is ready to be merged, create a Pull Request to the `mdwiltfong/secret-santa`. 

The PR will only be merged when the GH action passes all the tests and it's approved by a maintainer. 