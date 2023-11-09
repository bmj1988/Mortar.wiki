Welcome to the AA-API-PROJECT wiki!

Notable things about my project compared to everyone I talked to in class about theirs: 

1) I was the only one to forego the use of Express validators and use only Sequelize validators. Using a simple feature of Sequelize I added objects to the validation fields we were required to throw specific (and multiple) errors for. While this wasn't difficult, the fact that it was unique among my peers stands out to me. I don't think that adding the express validators would have accounted for much more code since it would all be handled through modular middleware, but it would definitely have resulted in more code.

2) I implemented a routing system underneath the URIs which used the req.originalUrl to determine the middleware I would need to use.

3) I did almost everything through middleware. This was the only thing that stood out to me that several other classmates also did.

4) I finished over a week ahead of schedule. I enjoyed the project and the freedom we enjoyed. When given a set of results I'm supposed to achieve by any means I deem fit (adhering to best practices, of course) I thrive.

5) For the get all spots by current user, I wrote a complex include for which very, very little information exists on the internet. Everyone I talked to solved the issue by running a sequelize.fn, which is a call to the database for every call that you make. This is an n+1 query which I avoided. This cost me a not-insignificant amount of development time which I could have used more efficiently, but in the end I avoided an N+1 that all of the peers I've talked with about it did not. I don't know if it was worth the time spent, but given that I finished the project significantly earlier than almost everyone else, I feel like it was worth deepening my knowledge of sequelize. 
