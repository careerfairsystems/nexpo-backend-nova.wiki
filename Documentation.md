# Relations of the Models

## ER-Diagram
![ER-backend](https://user-images.githubusercontent.com/47223000/189124703-798170da-b819-4726-aec0-5968addf7e79.png)

## Relations
Current relations between the tables in the model: 

`User(**Id**, Email, PasswordHash, Role, FirstName, LastName, PhoneNr, FoodPreferences, ProfilePictureUrl, _CompanyId_)`

`Student(**Id**, Guild, ResumeEnUrl, ResumeSvUrl, LinkedIn, MasterTitle, Year, _UserId_)`

`Company(**Id**, Name, Description, LogoUrl, Website, HostName, HostEmail, HostPhone)`

`CompanyConnection(**Id**, Rating, Comment, _StudentId_, _CompanyId_)`

`StudentSession(**Id**, Status, _StudentId_, _StudentSessionTimeslotId_, _StudentSessionApplicationId_)`

`StudentSessionTimeslot(**Id**, Start, End, Location, _StudentSessionId_, _CompanyId_)`

`StudentSessionApplication(**Id**, Motivation, Rating, _StudentId_, _CompanyId_, _StudentSessionId_)`

`Event(**Id**, Name, Description, Date, Start, End, Location, Host, Language, Capacity, TicketCount)`

`Ticket(**Id**, Code, PhotoOk, _EventId_, _UserId_) `






