# Overall Architecture

The overall architecture can currently be split into 6 components with different responsibilities. They are as follows: 

**Controller:** Receives and responds to http-requests by calling on appropriate methods in the other components to generate the desired outcome. To control the format of the input and output, may requests and db responses be converted to dto:s before being forwarded to repositories or sent as a response.   

**Repository:** Responsible for translating requests into queries against the model and converting query results to relevant data objects before returning them. 

**Model:** C# representation of the the database tables. 

**DTO:** Data Transfer Object that converts data to an object consisting of only relevant data. Can be used to prevent data leakage in http-responses or as an simplified method of moving data between different components.  

**Services:** Responsible for functionality outside the manipulation and gathering of data in the database. This entails token & file management, password validation and email services.

**Helpers:** Consists of helper functions for the controller. Currently only converts claims to intelligible data. 

![Overall_Architecture drawio (4)](https://user-images.githubusercontent.com/47223000/191040681-7c0c9409-48ca-4187-8ee0-023d1d1fc913.png)

**More in-depth resources:**

[Architecting-Modern-Web-Applications-with-ASP.NET-Core-and-Azure.pdf](https://github.com/careerfairsystems/nexpo-backend-nova/files/9549955/Architecting-Modern-Web-Applications-with-ASP.NET-Core-and-Azure.pdf)

[NET-Microservices-Architecture-for-Containerized-NET-Applications.pdf](https://github.com/careerfairsystems/nexpo-backend-nova/files/9549957/NET-Microservices-Architecture-for-Containerized-NET-Applications.pdf)

# Relations between Model tables

## ER-Diagram
![ER-backend drawio](https://user-images.githubusercontent.com/71351920/205117308-479f7094-d64b-40aa-b1ba-e6f81a99c90c.png)


## Relations
Current relations between the tables in the model: 

&nbsp; User(**Id**, Email, PasswordHash, Role, FirstName, LastName, PhoneNr, FoodPreferences, ProfilePictureUrl, _CompanyId_)

&nbsp; Student(**Id**, Guild, ResumeEnUrl, ResumeSvUrl, LinkedIn, MasterTitle, Year, _UserId_)

&nbsp; Company(**Id**, Name, Description, LogoUrl, Website, HostName, HostEmail, HostPhone)

&nbsp; CompanyConnection(**Id**, Rating, Comment, _StudentId_, _CompanyId_)

&nbsp; StudentSession(**Id**, Status, _StudentId_, _StudentSessionTimeslotId_, _StudentSessionApplicationId_)

&nbsp; StudentSessionTimeslot(**Id**, Start, End, Location, _StudentSessionId_, _CompanyId_)

&nbsp; StudentSessionApplication(**Id**, Motivation, Rating, _StudentId_, _CompanyId_, _StudentSessionId_)

&nbsp; Event(**Id**, Name, Description, Date, Start, End, Location, Host, Language, Capacity, TicketCount)

&nbsp; Ticket(**Id**, Code, PhotoOk, _EventId_, _UserId_) 






