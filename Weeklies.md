In this space we will present the evidence and results obtained from the weeklies, which are the ceremonies we have chosen for this project.

- [Sprint 0](#Sprint-0)
- [Sprint 1](#Sprint-1)
- [Sprint 2](#Sprint-2)
- [Sprint 3](#Sprint-3)

# Sprint 0
<details>
<summary>Reuniones del Sprint 0</summary>
<details>
<summary>Weekly 1: January 30</summary>
In this first meeting, we contacted and visited the company Con Empaques SAS in person, and we were able to listen to and identify their current problems, allowing us to begin proposing a possible solution.

![WhatsApp Image 2026-02-05 at 2 58 57 PM](https://github.com/user-attachments/assets/10328a6f-3608-48db-b8d9-76fc67ff47a8)

</details>
<details>
<summary>Weekly 2: February 06</summary>
This week we presented an optimal and practical solution to the company, explaining the idea and receiving their approval. We also successfully defined the technical, structural, and architectural aspects of the solution, making good progress on the first deliverable and beginning to plan sprint 1.

![WhatsApp Image 2026-02-06 at 4 44 59 PM](https://github.com/user-attachments/assets/8fd89b6c-7b1f-4dee-af2d-edbdf831a232)

</details>

<details>
<summary>Retrospective: February 11</summary>

During this Sprint 0, we clarified the problem we wanted to solve and the solution we would propose. We also defined the scope of this solution, proposing an application for creating optimal routes that will help the company with its entire logistics process. We defined the user stories and requirements, and we also conducted planning sessions and distributed our work for this Sprint 1.

</details>
</details>

---

# Sprint 1

<details>
<summary>Reuniones del Sprint 1</summary>
<details>
<summary>Weekly 4: February 20</summary>
In this first meeting of Sprint 1, we were able to showcase the progress each of us had made. Almost all of it was related to researching the technologies and algorithms needed to address our problem.

| Member                             | What work did you complete last week?                                                                                               | Are you facing any problems or issues?                                                                                       | What have you planned for this week?                                                                                                                       |
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **David Alejandro Gutiérrez Leal**| Last week, I focused on understanding the project requirements and defining how the system would be structured using the MVC architecture. | No major issues so far, only some minor clarifications about requirements.| I plan to start implementing the base structure of the system and begin working on the delivery drivers module.|
| **Laura Andrea Castrillón Fajardo**| I researched technologies that would allow us to assign delivery routes to the drivers.| No major issues so far, only some minor clarifications about requirements.| I hope to have defined the tools we will use for distributions points.
| **Samuel Martínez Arteaga**| I was able to make progress with the research into the different technologies we need for the management of the interactive map.| There are no problems with the investigation. | I hope to have defined the tools we will use in the interactive map.

</details>
<details>
<summary>Weekly 5: February 27</summary>

This week we were able to share the results of our research and begin developing our application

| Member| What work did you complete last week?| Are you facing any problems or issues?| What have you planned for this week?|
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **David Alejandro Gutiérrez Leal**| Last week, I started developing the delivery drivers module, including the creation of new drivers and initial work on update and delete functionalities. | No major issues, just ensuring proper organization following the MVC pattern.| I plan to complete the CRUD operations and add validations for business rules.|
| **Laura Andrea Castrillón Fajardo**| I started developing the microservice to distribute the points.|I had to gain a solid understanding of the structure of a microservice in order to know how to develop it.| I plan to have the entire microservice architecture ready.
| **Samuel Martínez Arteaga**| We finally decided that the tool for visualizing the map would be MapBox, and I researched its documentation to learn how to use it.| The MapBox tool is quite extensive with many features, however I have been able to learn its main operation. | This week I plan to begin implementing the interactive map using MapBox.

</details>
<details>
<summary>Weekly 6: March 6</summary>

This week we shared the coding progress we've made, without any major problems at this early stage.

| Member| What work did you complete last week?| Are you facing any problems or issues?| What have you planned for this week?|
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **David Alejandro Gutiérrez Leal**| Last week, I completed the CRUD operations for delivery drivers and implemented validations, such as preventing deletion when a driver has active deliveries. | No major issues, only focusing on correctly applying business rules.| I plan to start working on the scheduling functionality for delivery drivers.|
| **Laura Andrea Castrillón Fajardo**| Researched tool, ran proof-of-concept tests, and progressed on delivery part.| Some proofs of concept were more difficult to understand.| Fulfill system requirements and define Django structure.
| **Samuel Martínez Arteaga**| This week I managed to implement the interactive map using the MapBox API, providing visual support for routes and delivery points in the future.| There were no major problems with this implementation. | This week I plan to start showing the drop-off points on the map.

</details>

<details>
<summary>Weekly 7: March 13</summary>

This week we shared our code progress and how we can collaborate on our already implemented features.

| Member| What work did you complete last week?| Are you facing any problems or issues?| What have you planned for this week?|
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **David Alejandro Gutiérrez Leal**| Last week, I implemented the scheduling module, including active and inactive schedules, and ensured that only active drivers can receive assignments. I also contributed to the business case analysis and integration with other modules. | No major issues, only minor coordination during integration.|This week, I plan to implement the assignment of available couriers to deliveries or routes, ensuring that only available and active couriers are displayed and validated before assignment. I will also handle status updates (marking couriers as “in delivery”) and manage possible scheduling conflicts. Additionally, I plan to begin testing these functionalities using unit and integration tests.|
| **Laura Andrea Castrillón Fajardo**| Researched tool, ran proof-of-concept tests, and progressed on delivery part.| Some proofs of concept were more difficult to understand.| Fulfill system requirements and define Django structure.
| **Samuel Martínez Arteaga**| This week I managed to capture and illustrate the delivery points on the interactive map, creating the visual part and exposing those points to the backend.| There were no problems with the implementation. | This week I'm going to get a little ahead on the work for Delivery 1.
</details>
</details>

---

# Sprint 2
<details>
<summary>Reuniones del Sprint 2</summary>
<details>
<summary>Weekly 8: April 8</summary>
In this meeting we focused on discussing the progress of the functionalities we had.

| Member                             | What work did you complete last week?                                                                                               | Are you facing any problems or issues?                                                                                       | What have you planned for this week?                                                                                                                       |
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **David Alejandro Gutiérrez Leal**| Last week, I worked on preparing visual elements for the map display, including order status indicators and the general view of the application. | I am not facing any problems or issues at the moment.| This week, I plan to study and evaluate which framework would be most suitable for implementing unit testing.|
| **Laura Andrea Castrillón Fajardo**| I researched technologies that would allow us to assign delivery routes to the drivers.| No major issues so far, only some minor clarifications about requirements.| I hope to have defined the tools we will use for distributions points.
| **Samuel Martínez Arteaga**| This week I focused on the customer's perspective to track their order.| There are no problems . | Next week I will focus on the logic so that the customer can see the status of their order in real time and receive notifications.

</details>
<details>
<summary>Weekly 9: April 15</summary>

For this occasion, we had finished our functionalities and started testing, in addition to completing the deliverable.

| Member| What work did you complete last week?| Are you facing any problems or issues?| What have you planned for this week?|
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **David Alejandro Gutiérrez Leal**| Last week, I made significant improvements to the route management functionality for the logistics module. I also implemented several unit tests using Vitest on both the server and client sides, and worked on a route and order history feature. | I faced some difficulties when performing mathematical operations with dates, and also when defining tests, as I reached a point where it became challenging to continue increasing test coverage and meaningful test cases.| This week, I plan to support the delivery module and improve the existing unit tests to make them more robust and comprehensive.
| **Laura Andrea Castrillón Fajardo**| I started developing the microservice to distribute the points.|I had to gain a solid understanding of the structure of a microservice in order to know how to develop it.| I plan to have the entire microservice architecture ready.
| **Samuel Martínez Arteaga**| This week you can connect the client's logic to track your order with notifications.| There was no mayor problems. | This week I will focus on completing the deliverable and the presentation.

</details>
</details>


---

# Sprint 3
<details>
<summary>Reuniones del Sprint 3</summary>
<details>
<summary>Weekly 10: April 29</summary>
In this meeting we defined what is needed to complete the application 100%.

| Member                             | What work did you complete last week?                                                                                               | Are you facing any problems or issues?                                                                                       | What have you planned for this week?                                                                                                                       |
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **David Alejandro Gutiérrez Leal**| Last week, I worked on preparing visual elements for the map display, including order status indicators and the general view of the application. | I am not facing any problems or issues at the moment.| This week, I plan to study and evaluate which framework would be most suitable for implementing unit testing.|
| **Laura Andrea Castrillón Fajardo**| I researched technologies that would allow us to assign delivery routes to the drivers.| No major issues so far, only some minor clarifications about requirements.| I hope to have defined the tools we will use for distributions points.
| **Samuel Martínez Arteaga**| This week I've been able to finish up my things from the last sprint. | There are no problems . | I've defined the new features for the sprint that's about to begin.

</details>
<details>
<summary>Weekly 11: May 8</summary>

We are making progress on the last features and hotfixes that we still need to implement.

| Member| What work did you complete last week?| Are you facing any problems or issues?| What have you planned for this week?|
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **David Alejandro Gutiérrez Leal**| Last week, I made significant improvements to the route management functionality for the logistics module. I also implemented several unit tests using Vitest on both the server and client sides, and worked on a route and order history feature. | I faced some difficulties when performing mathematical operations with dates, and also when defining tests, as I reached a point where it became challenging to continue increasing test coverage and meaningful test cases.| This week, I plan to support the delivery module and improve the existing unit tests to make them more robust and comprehensive.
| **Laura Andrea Castrillón Fajardo**| I started developing the microservice to distribute the points.|I had to gain a solid understanding of the structure of a microservice in order to know how to develop it.| I plan to have the entire microservice architecture ready.
| **Samuel Martínez Arteaga**| This week I finished my main features.| There was no mayor problems. | Next week I'll be focusing on the pending hotfixes.

</details>

<details>
<summary>Weekly 12: May 15</summary>

We consider our functionalities complete, with only minor hotfixes remaining and the project deployment using Docker and GitHub actions.

| Member| What work did you complete last week?| Are you facing any problems or issues?| What have you planned for this week?|
|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **David Alejandro Gutiérrez Leal**| Last week, I made significant improvements to the route management functionality for the logistics module. I also implemented several unit tests using Vitest on both the server and client sides, and worked on a route and order history feature. | I faced some difficulties when performing mathematical operations with dates, and also when defining tests, as I reached a point where it became challenging to continue increasing test coverage and meaningful test cases.| This week, I plan to support the delivery module and improve the existing unit tests to make them more robust and comprehensive.
| **Laura Andrea Castrillón Fajardo**| I started developing the microservice to distribute the points.|I had to gain a solid understanding of the structure of a microservice in order to know how to develop it.| I plan to have the entire microservice architecture ready.
| **Samuel Martínez Arteaga**| I'm very happy to have finished all my pending tasks regarding features and hotfixes for the entire application.| There was no mayor problems. | I'm focused on implementing some DevOps and finalizing the delivery details.

</details>
</details>