## Thoughts following the API Project: 

1) I was the only one to forego the use of Express validators and use only Sequelize validators. Using a simple feature of Sequelize I added objects to the validation fields we were required to throw specific (and multiple) errors for. While this wasn't difficult, the fact that it was unique among my peers stands out to me. I don't think that adding the express validators would have accounted for much more code since it would all be handled through modular middleware, but it would definitely have resulted in more code.

2) I implemented a routing system underneath the URIs which used the req.originalUrl to determine the middleware I would need to use.

3) I did almost everything through middleware. This was the only thing that stood out to me that several other classmates also did.

4) I finished over a week ahead of schedule. I enjoyed the project and the freedom we enjoyed. When given a set of results I'm supposed to achieve by any means I deem fit (adhering to best practices, of course) I thrive.

5) For the get all spots by current user, I wrote a complex include for which very, very little information exists on the internet. Everyone I talked to solved the issue by running a sequelize.fn, which is a call to the database for every call that you make. This is an n+1 query which I avoided. This cost me a not-insignificant amount of development time which I could have used more efficiently, but in the end I avoided an N+1 that all of the peers I've talked with about it did not. I don't know if it was worth the time spent, but given that time was not a pressing factor I am happy with the result.

## Thoughts following the Fullstack project

1) I discarded the strictest of the wireframes where I felt like it degraded the application, and when the application was fully functional, I built bridges back to the functionality in the requirements. For instance, I opened modals for spot details when they were clicked in main. These were fully functional but precluded the use of a modal to leave a review (I managed this in a way I felt was more elegant and please to the eye), so I included a link in the description to open a new page (rather than modal), where all the strictest requirements could be fulfilled.

2) I crafted a visual identity for the application early. I felt like it would make it easier to make data modeling decisions, and often worked step by step crafting components and CSS at the same time.