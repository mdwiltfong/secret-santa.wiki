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

## How to Contribute

First, fork the repository. Afterwards, clone the fork into your local dev environment. You should then make a new branch that will contain all your suggested changes. Make commits to this branch. When the branch is ready to be merged, create a Pull Request to the `mdwiltfong/secret-santa`. 

The PR will only be merged when the GH action passes all the tests and it's approved by a maintainer. 