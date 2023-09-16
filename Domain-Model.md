## What is Domain Model

According to [Wikipedia](https://en.wikipedia.org/wiki/Domain_model)

In [software engineering](https://en.wikipedia.org/wiki/Software_engineering), a domain model is a [conceptual model](https://en.wikipedia.org/wiki/Conceptual_model_(computer_science)) of the [domain](https://en.wikipedia.org/wiki/Domain_(software_engineering)) that incorporates both behavior and data.

A domain model is a system of abstractions that describes selected aspects of a sphere of knowledge, influence or activity. The model can then be used to solve problems related to that domain. The domain model is a representation of meaningful real-world concepts pertinent to the domain that need to be modeled in software. The concepts include the data involved in the business and rules the business uses in relation to that data. A domain model leverages natural language of the domain.

## Domain Model of KU Poll

![DOMAIN MODEL drawio(1)](https://github.com/Sosokker/ku-polls/assets/22256420/9bc0191d-2081-4135-952f-3a6c7dd044eb)

## Explanation

1. `django.contrib.auth.User`
   - Represent Users and use [Django builtin Authentication Model](https://docs.djangoproject.com/en/4.2/topics/auth/default/#user-objects)
2. `Question`
   - Represent Question(Poll). It contain `question_text` that represent question of Poll and contain other information such as 
       - Number of Participant.
   - Contain business logic that calculate trend and engagement.
   - Contain a way to check about upvote and downvote
3. `Choice`
   - Represent each Choice for each `Question`
4. `Vote`
   - Represent Vote that each user cast. Users will vote on the `Choice` they prefer and model will create Vote objects that link `User` with `Choice`.
5. `SentimentVote`
   - Represent **Like (Upvote)** and **Dislike (Downvote)**.
6. `Tag`
   - Represent tag or category. Question will gather these tags.

