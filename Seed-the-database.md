No automatic seeding is done in the development environment yet so we have to do it manually. We should probably add it as it is not a big change but the manual approach is quite nice since you get good overview of the database and makes it easy to reset the database if needed. If we move the seeding to the app itself we get the benefits of type safety and don't have to update this page though.

First you need to migrate the database to the latest version. If you are unsure if you have already done it you can always repeat this step since it does nothing if you are already at the latest. In Visual Studio, open the "Developer Console" view and run the following command:

```PowerShell
dotnet tool restore
dotnet ef database update
```

All tables and relations should now have been created in the database. The next step will seed it.

Connect to the database using your favourite tool, for example DataGrip. Run the SQL script below this paragraph in a new console or however you want. It might be a good idea to keep the console/script open so you can quickly reset the database. Make sure that you are aware that the first row removes all data from the tables so you don't lose any data by mistake though. Also note that the passwords used for the accounts are all the same and it is "password".

```SQL
TRUNCATE TABLE "Companies" CASCADE;
TRUNCATE TABLE "Users" CASCADE;
TRUNCATE TABLE "Students" CASCADE;
TRUNCATE TABLE "Events" CASCADE;
TRUNCATE TABLE "Tickets" CASCADE;
TRUNCATE TABLE "StudentSessionTimeslots" CASCADE;
TRUNCATE TABLE "StudentSessionApplications" CASCADE;
TRUNCATE TABLE "StudentSessions" CASCADE;
TRUNCATE TABLE "CompanyConnections" CASCADE;

INSERT INTO "Companies"("Id", "Name", "Description") VALUES
    (1, 'Apple', 'A fruit company'),
    (2, 'Google', 'You can find more about us by searching the web'),
    (3, 'Spotify', 'We like music'),
    (4, 'Facebook', 'We have friends in common');
ALTER SEQUENCE "Companies_Id_seq" RESTART WITH 5;

INSERT into "Users"("Id", "Email", "PasswordHash", "Role", "FirstName", "LastName", "CompanyId") VALUES
    (1, 'admin@example.com', '$2a$10$2tuzCegUYJjYgjeW870LgONjBWoilfkATPDOZlF0tH1D7ZCgTaa2i', 0, 'Admin', 'Developer', NULL),
    (2, 'student1@example.com', '$2a$10$2tuzCegUYJjYgjeW870LgONjBWoilfkATPDOZlF0tH1D7ZCgTaa2i', 1, 'Alpha', 'Student', NULL),
    (3, 'student2@example.com', '$2a$10$2tuzCegUYJjYgjeW870LgONjBWoilfkATPDOZlF0tH1D7ZCgTaa2i', 1, 'Beta', 'Student', NULL),
    (4, 'student3@example.com', '$2a$10$2tuzCegUYJjYgjeW870LgONjBWoilfkATPDOZlF0tH1D7ZCgTaa2i', 1, 'Gamma', 'Student', NULL),
    (5, 'rep1@company1.example.com', '$2a$10$2tuzCegUYJjYgjeW870LgONjBWoilfkATPDOZlF0tH1D7ZCgTaa2i', 2, 'Alpha', 'Rep', 1),
    (6, 'rep2@company1.example.com', '$2a$10$2tuzCegUYJjYgjeW870LgONjBWoilfkATPDOZlF0tH1D7ZCgTaa2i', 2, 'Beta', 'Rep', 1),
    (7, 'rep1@company2.example.com', '$2a$10$2tuzCegUYJjYgjeW870LgONjBWoilfkATPDOZlF0tH1D7ZCgTaa2i', 2, 'Gamma', 'Rep', 2),
    (8, 'rep1@company3.example.com', '$2a$10$2tuzCegUYJjYgjeW870LgONjBWoilfkATPDOZlF0tH1D7ZCgTaa2i', 2, 'Delta', 'Rep', 3),
    (9, 'rep1@company4.example.com', '$2a$10$2tuzCegUYJjYgjeW870LgONjBWoilfkATPDOZlF0tH1D7ZCgTaa2i', 2, 'Epsilon', 'Rep', 4);
ALTER SEQUENCE "Users_Id_seq" RESTART WITH 10;

INSERT INTO "Students"("Id", "Guild", "UserId") VALUES
    (1, 2, 2),
    (2, 4, 3),
    (3, 7, 4);
ALTER SEQUENCE "Students_Id_seq" RESTART WITH 4;

INSERT INTO "Events"("Id", "Name", "Description", "Date", "Start", "End", "Location", "Host", "Language", "Capacity") VALUES
    (1, 'Breakfast mingle', 'Breakfast with SEB', '2021-10-08', '08:15', '10:00', 'Cornelis', 'SEB', 'Swedish', 30),
    (2, 'Bounce with Uber', 'Day event at Bounce with Uber', '2021-10-10', '09:00', '16:00', 'Bounce Malmlö', 'Uber', 'English', 10),
    (3, 'CV Workshop with Randstad', 'Make your CV look professional with the help of Randstad', '2021-10-15', '13:30', '15:00', 'E:A', 'Randstad', 'Swedish', 3);
ALTER SEQUENCE "Events_Id_seq" RESTART WITH 4;

INSERT INTO "Tickets"("Id", "Code", "PhotoOk", "EventId", "UserId") VALUES
    (1, '82a87a0c-c4d1-4caa-b758-f38bda002665', true, 1, 2),
    (2, 'b71d9e2d-2853-4502-b0d0-02e8d8d9f08f', false, 1, 3),
    (3, '95ee1a6b-7171-47ce-b5f3-14f949571a1d', true, 2, 2),
    (4, 'ad4b4fdb-053c-4f7b-935b-8f0007b7afaf', true, 2, 3),
    (5, 'daa0ddb2-b734-4ffa-a26e-c261beca6e3b', true, 3, 2),
    (6, '2140bc14-0a68-47f5-8dcf-03fae8f1bece', true, 3, 3),
    (7, 'edf987b5-1745-4c09-922a-bd80c022f3e3', true, 3, 4);
ALTER SEQUENCE "Tickets_Id_seq" RESTART WITH 8;

INSERT INTO "StudentSessionTimeslots"("Id", "Start", "End", "Location", "CompanyId") VALUES
    (1, '2021-11-01 10:00', '2021-11-01 10:15', 'Zoom', 1),
    (2, '2021-11-01 10:15', '2021-11-01 10:30', 'Zoom', 1),
    (3, '2021-11-01 10:30', '2021-11-01 10:45', 'Zoom', 1),
    (4, '2021-11-02 10:00', '2021-11-02 10:15', 'Zoom', 2),
    (5, '2021-11-02 10:15', '2021-11-02 10:30', 'Zoom', 2),
    (6, '2021-11-03 10:00', '2021-11-03 10:15', 'Zoom', 3),
    (7, '2021-11-03 10:15', '2021-11-03 10:30', 'Zoom', 3);
ALTER SEQUENCE "StudentSessionTimeslots_Id_seq" RESTART WITH 8;

INSERT INTO "StudentSessionApplications"("Id", "Motivation", "Rating", "StudentId", "CompanyId") VALUES
    (1, 'Jag är bra1', 3, 1, 1),
    (2, 'Jag är bra2', 2, 2, 1),
    (3, 'Jag är bra3', 5, 3, 1),
    (4, 'Jag är bra4', 3, 1, 2),
    (5, 'Jag är bra5', 3, 2, 2),
    (6, 'Jag är bra6', 3, 3, 2),
    (7, 'Jag är bra7', 4, 2, 3);
ALTER SEQUENCE "StudentSessionApplications_Id_seq" RESTART WITH 8;

INSERT INTO "CompanyConnections"("Id", "Rating", "Comment", "StudentId", "CompanyId") VALUES
    (1, 4, 'Verkar som en trevlig person', 2, 4);
ALTER SEQUENCE "CompanyConnections_Id_seq" RESTART WITH 2;
```