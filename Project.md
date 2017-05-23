## Problem Statement

In Ghana, finding reliable professionals to contract to do small businesses is very difficult. Most of the time, people call a friend or colleague to ask if they know someone who could potentially do the job or might simply roam the neighborhood for a while until they came across a person or sign that leads them to a contractor. Most of the time, the measure of the contractors’ ability are inaccurate predictions as a result of conversations with these contractors. This also poses a security threat as there is no way to identify a contractor in the case of bad work done or as in many cases, theft.

## Proposed Solution

Ghanaians require a web application that links clients to contractors. In this application, contractors sign up to the app with their identifying information and in some cases, will need to provide extra details for the sake of security. Clients should be able to log in to the application and search for contractors within a given distance from them that could possibly complete the job. Alternatively, clients can put up a job description and contractors can sift through tasks in an attempt to match with a client. The client selects one or more desired contractors to complete the job, and gets a match when a contractor accepts his job, and then will be able to text and call each other through the application to finally decide on whether or not the job gets done.

### Domain Objects

•	Task – A task that that has been posted for contractors to be able to sift through.

•	Match – A connection between a contractor and a client for a specific job

•	Follow – A general connection between a client to a contractor, a contractor to another contractor or a client to a client.

•	Ratings/Reviews – A rating/review that is given per job completed by the contractor.

•	News – An update about new tasks, assigned jobs and jobs that have been completed

•	Newsfeed – There would be a global newsfeed, and a user specific newsfeed containing News objects about tasks assigned and jobs that have been completed.

•	Advertisement – Contractors will be able to pay to advertise their job

### Human Users

•	Anonymous user – A user that is not logged into the application

•	Admin – In charge of the application

•	Client – A client that would like a job

•	Contractor – A person that has signed up for jobs

### User Functionality

•	Anonymous user

o	Search for contractors for a particular job

o	Look at tasks that have been posted

o	Look at global news feed 

o	Read limited information about a contractor


•	Admin (Including but not limited to) 

o	Delete tasks

o	Nullify matches

o	Suspend accounts

o	Delete accounts

o	Delete Reviews

o	Other CRUD operations deemed necessary for the safe running of the application


•	Client

o	Search for contractors for a particular job

o	Look at tasks that have been posted

o	Look at global news feed 

o	Look at the personalized news feed

o	Match with contractor

o	Pay contractor

o	Review contractor


•	Contractor

o	Search for tasks within their domain

o	Look at global news feed

o	Look at personalized news feed

o	Match with client

o	Receive payments

o	Review users



### User-User relations

•	Anonymous 

o	None


•	Admin

o	None


•	Client

o	Follow another client

o	Follow a contractor

o	Match with a contractor

o	Pay contractor


•	Contractor

o	Follow another contractor

o	Match with client

o	Receive payment from client



### User-Object relations


•	Anonymous

o	Read newsfeed

o	Read ratings/reviews

o	Read tasks


•	Admin (Including but not limited to)

o	Read and delete tasks 

o	Read and delete news

o	Read and Delete 

o	Read and Delete reviews

o	Create, Read and Delete advertisements


•	Client

o	Create*, Read, Update* and Delete* Task

o	Read news

o	Create and Read reviews


•	Contractor

o	Read and Update* Task

o	Create and Read reviews

o	Read news


### Object-Object Relations

•	Task 

o	Match

o	News


•	Match 

o	Task

o	News


•	Follow

o	News


•	Ratings/Reviews 

o	News

o	Task


•	News 

o	Follow

o	Match

o	Task

o	Review


•	Newsfeed 

o	News


•	Advertisement 

