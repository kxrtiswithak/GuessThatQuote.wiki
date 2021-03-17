## About

I was tasked the challenge of developing a full stack application using Spring, Thymeleaf and SQL.

The theme of the application could be anything I like but needed to showcase CRUD functionality. I needed to aim to implement the following:

1. A login page
2. A level of user which can view the database details
3. A level of user which can edit and add to the database
4. Unit testing of the application (Spring Tests and JUnit)

I began working on the project Wednesday morning, presenting the application in front of the Sparta Global Academy on Friday Afternoon. I needed to be prepared show the functionality of the application as well as the architecture (packages and classes)

Below is a summary of how I broke down and managed my project, adopting Scrum.

## Sprint 0

### Planning

I started off by writing down some [requirements](../Requirements), which I then made into user stories, ensuring none were EPICs, which can be found on the [project board](../../projects/1). With each user story I made sure to include a Definition of Done and test cases, as well as any dependencies within the labels. 

Take [US0004](../../issues/4) for example: if I was having any difficulty discerning what it would take to achieve this, the DoD clarifies that I should not be seeing standard readable strings in the database for passwords. The test cases also elaborate that the passwords should match encoded plain text, verifying that the user can still login. The label [`US0003`](../../issues/3) can also be seen, meaning that I have to make the `users` table before encrypting the password.

### Review

For this project, I acted as both the developer and product owner. After running my user stories by my trainer for feedback and guidance, and making the refinements he suggested, I compared the user stories to the initial requirements I had set out, ensuring all bases were covered. Once I was satisfied that was the case, I proceeded into planning for Sprint 1.

## Sprint 1

### Planning

I decided to start with the data, since I would regard this project as data-driven, thus the data being the foundations, building from the ground up. I added all database related user stories (`US0001-9`) to the sprint backlog, adding them all to the [Database milestone](../../milestone/1), so that I could easily track my progress.

I added branch protection rules to `master`, so that changes could only merged using pull requests, thus adding a layer of review. Although this mechanic is generally used in group projects and this was individual, I felt this measure acted as a safety net and prevented mistakes from having devastating ramifications. Changes would be pushed and tested in `dev` before merging with `master`, ensuring all changes were production ready.

### Execution

### Review

### Retrospective

