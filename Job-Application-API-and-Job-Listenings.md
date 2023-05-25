In this API, we will implement the endpoints: 
1. POST http://localhost:3000/api/login
The user enter its credentials, and the server authenticate them, and create a session to enter the system and navigate through the pages using session info.

2. POST http://localhost:3000/api/submission
The user fill the form and send a POST request to be stored in the company employer submissions so they can manage and view them.

3. GET http://local:3000/api/submission/view parameter: employer ID
The employer of a specific company can see the job application submissions of a specific position in their company.

4.POST GET http://local:3000/api/submission/manage body: Current status determined by the employer.
This POST request is sent to the server by the employer interface, and determines what is the status of the app. submission, in order to  take the next step.g
