# Overall Architecture
**Model:** The tables of the db.

**Repository:** Queries the model.

**Controller:** Recieves http-requests and responds with a DTO by gather relevant data and transform it through corresponding repository and DTO. 

**DTO:** Converts the result from the repository queries to a DataTransferableObject mainly as a prevention to data leakage. 

**More resources:**

[Architecting-Modern-Web-Applications-with-ASP.NET-Core-and-Azure.pdf](https://github.com/careerfairsystems/nexpo-backend-nova/files/9549955/Architecting-Modern-Web-Applications-with-ASP.NET-Core-and-Azure.pdf)

[NET-Microservices-Architecture-for-Containerized-NET-Applications.pdf](https://github.com/careerfairsystems/nexpo-backend-nova/files/9549957/NET-Microservices-Architecture-for-Containerized-NET-Applications.pdf)

# Relations of the Models

## ER-Diagram
![ER-backend](https://user-images.githubusercontent.com/47223000/189124703-798170da-b819-4726-aec0-5968addf7e79.png)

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






