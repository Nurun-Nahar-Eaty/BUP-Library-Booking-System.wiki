# Software Requirements Specification for BUP Library Booking System

**Prepared by**  
Nurun Nahar (2054901066)  
Arpa Tasnim (2054901079)  
Ayesha Noor (2054901091)  
Sharmin Sultana Nupur (2054901094)

**Bangladesh University of Professionals,**  
**Department of ICT(BICE-2020)**   
**17 August 2022.**
# Revision History

|   **Name**  | **Date** | **Version** |
|:-----------:|:--------:|:-----------:|
| Nurun Nahar | 17.08.22 |     1.0     |


# 1.	Introduction
## 1.1	Purpose 
The main purpose of this document is to illustrate the requirements of the project BUP Library Booking System. The document gives the detailed description of the both functional and non-functional requirements proposed by the client. The purpose of this project is to provide a friendly environment to create booking system for library members of BUP library. It provides different facilities to the users and make the system secure and error free. It reduces labor and provide the same functionalities as of the manual system but with less time wastage and quick response.
## 1.2	Document Conventions
The following are the documentation used in this document:
 * 	 This document was created based on the IEEE template for System Requirement Specification Documents
*  	Entire document is aligned justified
*  	Main heading: Times New Roman, 18 size, Bold
*  	Sub-heading: Times New Roman, 14 size, Bold
*  	Body: Times New Roman, 12 size
## 1.3	Intended Audience and Reading Suggestions
This SRS document is designed for the developers of the system, the documentation writer, the designer and BUP librarians. This document need to read sequentially. Below is a brief overview of each part of the document
* 	Part 1(Introduction): This section has the summery of the BUP library booking system project including purpose, project scope, and general system 
 details.
* 	Part 2(Overall description): This section describe the functionalities, characteristics and environment of the product
* 	Part 3(External Interface Requirements): In this section  the user interface and other interfaces like hardware and software are described.
* 	Part 4(System feature): Here are the features of the project.
* 	Part 5(Other Requirements): Here are the additional constrains and attributes are discussed.
* 	Part 6(Appendix): This section contains extra information which may help the readers.
## 1.4	Project Scope
Library Booking System is basically updating the manual library system of BUP into an internet-based application so that the users can know the details of their accounts, availability of books, and maximum limit for borrowing, fines, and online payment for fines, etc. The project is specifically designed for the use of librarians and library users of the BUP library. 
The product will work as a complete user interface for the library booking process and library usage from users. Library Booking System can be used to manage its book borrowing system, monitor the fines and also users can view their profile to check the dues against their IDs. The project can be easily implemented under various situations. We can add new features as and when we require, making reusability possible as there is flexibility in all the modules. 
## 1.5	References
* 	https://dipeshagrawal.files.wordpress.com/2018/07/srs-library-management-system.pdf
* 	https://www.studocu.com/row/document/comsats-university-islamabad/software-engineering/srs-srs-of-a-library-management-system/10336391
# 2.	Overall Description
## 2.1	Product Perspective
This online library booking system is a web-based service as an alternative to the paper-based booking system. This system will greatly benefit not only the students but also the librarian. This system will enable the user to search for a book & check whether the book is available or not. It will also provide some other facilities. Compared to a paper-based system keeping track of the books will be two times easier for the librarian
## 2.2	Product Features
This system is expected to have various functions which will ensure the quality of services. Some of the functions, that we intend to add to our system are :
* 	Log in and Log out
* 	Search for a book
* 	Request for an issue
* 	Information about the book
* 	Online fine payment system
* 	Request for holding a book
* 	Online book return date renew 
* 	Current location of the book in the library etc.
## 2.3	User Classes and Characteristics
The students of BUP will be the desired users of our system. The librarian will also have administrative access to this. The existing method of the library booking system has some limitations. According to the client, sometimes it is really difficult to locate a book from a library for user and it is difficult to monitor the fine also the fine payment system is not good.
The librarian will be able to:
* 	Issue a book for the members
* 	View list of the books
* 	Check report on existing books
* 	Can Monitor the fines easily
The members, basically the students will be able to:
* 	Request for an issue 
* 	View a list of the books
* 	Check the information on existing books
* 	Request for hold ( if the book is not currently available)
* 	Pay their fine
Again sometimes, students take a lot more time than is permitted to return a book. It takes a lot of effort to ensure all students are clearing their library fine properly due to insufficient management of the existing method. So, we expect to develop a web-based library booking system that will solve all the concerns mentioned above.
## 2.4	Operating Environment
The operating environment for the library booking system help service is as listed below.
* 	Operating System: Windows 10
* 	Database: MYSQL.
* 	Platform: PHP, Laravel Framework
## 2.5	Design and Implementation Constraints
* 	The system must be usable for every current student of the university
* 	Adding books to the database will need a lot of memory
* 	The system must be developed within a given period of time
* 	The codes must be error-free
## 2.6	User Documentation
User documentation includes:
* 	The help button will be available everywhere
* 	Users will be able to download the user manual from the help section
## 2.7	Assumptions and Dependencies
There are some assumptions & dependencies regarding this project. The user must have a device that supports an internet connection. All the users must be familiar with web browsing. Users also need to have an internet connection to use our product.
# 3.	External Interface Requirements
## 3.1	User Interfaces
The user interface requirements are concerned with the user interface and how information is presented to the user. It is very important for the interface to be accessible for all the modules without any extra hard work or efforts. Each interface needs to the best and easy for the one using it.
In this project we have 2 levels of user:
Administration Module:
* 	Admin can log in to the system
* 	Admin can view user information 
* 	Admin can control fine. Imposed on user
* 	System can send notification to user
* 	Admin can control user’s transaction
* 	Admin can send message to user
User Module:
* 	User can get them to register to the system
* 	User can login to the system
* 	User can view their personal information
* 	User can request for online deadline renew
* 	User can make online transaction to pay their fines
* 	User can send message to admin
## 3.2	Hardware Interfaces
* 	The Intel Core i5 2nd Generation processor is utilized because it is faster than other processors, ensures reliable and consistent performance, and allows us to run our PC for extended periods of time. With the help of this processor, we may continue working on our project without any concerns
* 	The utilization of 1 GB of RAM allows for quick reading and writing, which helps with processing
## 3.3	Software Interfaces
Supports more features and is more user friendly
* 	Windows 10 is used as Operating System as it is more stable, supports more features, and, is more user-friendly.
* 	MYSQL is used as a database because it is straightforward to manage and retrieve entries using English-language queries that are simple to understand and construct.
* 	The entire code is written in Laravel, and websites are developed using Cascading Style Sheets (CSS), Java Script for styling, and PHP for server-side scripting.
## 3.4	Communications Interfaces
* 	GUI will be the standard for communications. Because the user running the system won't have any assistance, the interface needs to be extremely intuitive or engaging
* 	Anyone with only a very basic understanding of computers may utilize the interface because it is so user-friendly. Asterisks on the password panel can be used to make a password private if you choose

# 4.	System Features
## 4.1	Log in
### 4.1.1	Users
This feature is used by both users and admin. The user and an admin log in to the system using this feature. Before they can access the system, they must provide their user id and password. The user ID and password will be checked, and if either is found to be invalid, the user will not be permitted to access the system.
### 4.1.2	Input-Output
* 	Input: Enter the User-ID and password provided.
* 	Output: User will be able to use the features of software.

REQ-1:  The user’s password MUST never be exposed to compromise.
REQ-2: User session logs stored for usability and other research MUST be anonymous.
## 4.2	Admin Panel
### 4.2.1	View user information
#### 4.2.1.1	View
Admin can see the profile of the user. Admin can only view the fine imposed on the user or check the list of the book issued against a user ID
#### 4.2.1.2	Input-output
* 	Input: Enter user’s ID
* 	Output: Admin will be able to see the book occupied by the user or the amount of fine imposed on the user.

REQ-3: Personal data of users MUST always be shielded from admin.
### 4.2.2	Automation in Fine Control
#### 4.2.2.1	Fine information
Admin can calculate the fine. If it crosses the date of return and the user does not renew, then fine will be automatically added to the user's account.
#### 4.2.2.2	Fine processing 
* 	Input: Check for fines
* 	Output: Details about fines on different books issued by the user
* 	Processing : The fine will be calculated, if it crossed the date of return and the user did not renew it then, action will be taken.
REQ-4: Fine must be added to the user’s account.
### 4.2.3	Sending Reminder
#### 4.2.3.1	Notification 
System can send a notification to users before their return date of the book and make them alert.
#### 4.2.3.2	Input-output
* 	Input: Send notification to user
* 	Output: User will be notified about the return date
REQ-5: A book MUST be borrowed from the library by the user.
### 4.2.4	Control User Payment and Bill Clearance
#### 4.2.4.1	Bill Clearance
Admin can manage the user's payment history and can also sent a bill clearance to the user's profile.  
#### 4.2.4.2	Input-output
* 	Input: Clearance will be sent to user’s account.
* 	Output: User will be able to see if the bill is cleared or any due needs to pay.
REQ-6: User’s payment MUST be controlled by the admin.
### 4.2.5	Message User
#### 4.2.5.1	Chatting system
The admin can contact with the user directly. Additionally, they can respond via messaging to any requests or questions made by the user.
#### 4.2.5.2	Input-output
*	Input: Sent message to user.
*	Output: User reacts in line with the message.
REQ-7: User account’s information MUST be known by the admin.
## 4.3	User Panel
### 4.3.1	Registration
#### 4.3.1.1	Create account
This allows the user to create new account and get registered into the library system.
#### 4.3.1.2	Input-output
*	Input: User will have to register/sign up.
*	Output: Confirmation of registration status and a ID and password will be generated and mailed to the user.
*	Processing: All details will be checked and if any error is found then an error message is displayed else ID and password will be generated.
REQ-8: System MUST instantly deliver user ID and password.
### 4.3.2	View Profile
#### 4.3.2.1	Profile
The user can see all the information they have provided. They can also check how many books they have issued or if they have some fine or not and whether they have to return it or not.
#### 4.3.2.2	Input-output
*	Input: User will login to their account.
*	Output: View all the personal information they provided while registration.
REQ-9: The system MUST display the user account information including user ID, last and first name, and user position, privilege.
### 4.3.3	Online Deadline Renew
#### 4.3.3.1	Online renewal system
The user can renew the deadline of a book for maximum three times. For additional renewals, they need to go to the library physically.
#### 4.3.3.2	Input-output
*	Input: User will request for renewing
*	Output: Request is processed and responded in accordance to the protocols.
### 4.3.4	Online Payment
#### 4.3.4.1	Digital payment
User can see if any fine is due or not and can makes transaction by online payment system.
#### 4.3.4.2	Input-output
*	Input: Login to user account
*	Output: See information regarding bill and payment history.
REQ-10: Online transaction method MUST be introduced to the user.
### 4.3.5	Message Admin
#### 4.3.5.1	Chatting system
User can ask any question or query to the admin, through messages. They can also request if they need more time.
#### 4.3.5.2	Input-output
*	Input: Sent message to admin.
*	Output: Admin reacts in line with the message.
REQ-11: Admin MUST track user’s profile and their online transaction.
# 5.	Other Nonfunctional Requirements
## 5.1	Performance Requirements
*	The system shall allow the users to access the library services 24 hours a day and seven days a week. 
*	In case of system failure, the problem should be resolved in less than 2 hours except for some exceptional cases.
*	The system shall respond to the user request in not less than two seconds from the time of the request submittal. The system shall be allowed to take more time when doing large processing jobs. 
* 	Responses to view information shall take no longer than 5 seconds to appear on the screen.
* 	It is expected that the database would perform functionally all the requirements that are specified by the university.
* 	The system should accurately provide real-time information taking into consideration various concurrency issues. The system shall provide 100% access reliability.
## 5.2	Safety Requirements
* 	The database may get crashed at any certain time due to a virus or operating system failure. Therefore, database backup is required
* 	Both data and the software should be backed up periodically
## 5.3	Security Requirements
* 	The developed database shall be secured enough
* 	Unauthorized information modification or destruction shall be avoided
* 	The non-repudiation and information authenticity shall be ensured
* 	 The information shall be available to access and use all the time and with reliable access. Certainly, it must be true for those who have the right to access
## 5.4	Software Quality Attributes
* 	The Quality of the database shall be maintained in such a way so that it can be very user-friendly to all the users of the database
* 	The system will be robust
* 	If the connection between the user and the system gets broken prior to the request being confirmed or canceled the system shall enable the user to recover the complete request
## 5.5	Business Rules
General borrowing rules:
* 	The Maximum number of books that can be borrowed is 5.
* 	Books must be returned within 4 weeks
* 	Customers are unable to borrow items if there are items overdue on the borrower's account
* 	Customers are invoiced for items that have not been returned.

 When an item will be loaned the following information will be recorded:
* 	Borrowers ID
* 	Item ID
* 	Date borrowed
* 	Return due date
* 	The item is flagged as borrowed
 
When an item will be returned the following information will be updated:
* 	The item will be flagged as returned

The customer’s following information must be supplied to borrow a book:
* 	Name
* 	Address
* 	Phone number
* 	Email address
* 	Age
* 	BUP ID
* 	Each borrower has a unique identifier (ID)

# 6.	Other Requirements
## 6.1	Database Access

This system needs the access to the existing library management systems book database to function properly.
## 6.2	Usability Requirements
* 	Primarily the system shall allow the users to access the system from any mobile or web browser.
* 	The system might also be accessed from the phone using an android application.
* 	The system shall use an android application as an interface. Since all users are familiar with the general usage of the mobile app, no special training shall be required. The system shall be user-friendly which will make the system easy.
## 6.3	Reliability Requirements
* 	The system shall be 100% reliable due to the importance of data and the damages that can be caused by incorrect or incomplete data. 
# Appendix A: Glossary
## Definitions, Acronyms and Abbreviations
The following are the list of definitions, acronyms and abbreviations used in this document and project:
* 	User: Library members of BUP assigned with id
* 	Client: intended users for the software
* 	SQL: Structured Query Language; used to retrieve information from a database
* 	Laravel: is a PHP web application framework with expressive, elegant syntax
* 	Interface: used to communicate across different mediums
* 	IEEE: Institute of Electrical and Electronics Engineers
* 	SRS: Software Requirement Specification
* 	BUP: Bangladesh University of Professionals


