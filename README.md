# CS-320
# Nicholas Deniz

How can I ensure that my code, program, or software is functional and secure?

I make sure to fully understand the requirements and what they are asking for. I would then write unit tests to cover those cases. In my CS320 projects I used JUnit tests to make sure that each service, Contact, Task, and Appointment, enforce the rules set. Rules like ID length, needed fields, and correct dates. To make it secure I validate inputs, do not store more data than needed, and have clear error handling for incorrect data. Running the tests regularly and reviewing the code can make sure I catch bugs and keep it functional. 

How do I interpret user needs and incorporate them into a program?

I interpret user needs by reading through the requirements and then incorporating it into specific behaviors and restriction in the code. If a user needs contact information I would make sure that phone numbers have only 10 digits and that address can't go over a specific length. I would enforce those rulesin the tests. I would also think outside the box and from a users needs to best optimize the code. For example, if a user entered incorrect data I would have tests to handle that. 

How do I approach designing software?

I approach designing software by breaking it into small pieces with clear guidelines. In this project that meant separate classes and services for Contatcs, Tasks, and Appointments, instead of just one class. I would understand what data each class would have, what it would do, and how the whole system functions together. I also keep testing in mind when designing. Writing unit tests for each class and service.  
