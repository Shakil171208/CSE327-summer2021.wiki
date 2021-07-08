# Software Requirements Specication for Online Voting System
**Prepared by**  
Shakil Ahmed (1712081042)   
Sadia Iqbal (1713008042)   
Maliha Afroz Mohona (1711561642)  
Syed Hasan Raihan (1610851642)  
Deep Saha (1612285642)      

***

North South University  
Dept. of Electrical and Computer Engineering  
CSE327  
Section-4  
Submitted to Md. Mushque Anwar (MMA1)  
7th, July 2021   


***

# Revision History   


| Revision | Date       | Author(s)        | Description                                                                                                |
|----------|------------|------------------|------------------------------------------------------------------------------------------------------------|
| 1        | 06-07-2021 | S.Iqbal          | Chapter 1 -  Purpose, Intended Audience,  Intended Use, Product Scope, Risk Definition                     |
| 2        | 06-07-2021 | M.A.Mohona       | Chapter 2 - User Classes and Characteristics,  User Needs,Operating Environment, Constraints,  Assumptions |
| 3        | 06-07-2021 | S.Ahmed & D.Saha | Chapter 3 – Functional Requirements                                                                        |
| 4        | 06-07-2021 | S.H.Raihan       | Chapter 3 - Non Functional Requirements                                                                    |
| 5        | 09-07-2021 |                  | Final Version                                                                                              |


***
# Chapter 1   
### Introduction   
Online voting will improve the proper way to keep information about votes
it will enable the The Independent National Electoral Commission (INEC) to
achieve its aim during the election. Since the relevant information needed will
be available and accurate, this can enable them to achieve their target in eradi-
cating and prevention of electoral mal-practices like rigging of election and other
negating acts.We will make a Online Voting poll website for our project.We will
make a Online Voting poll website for our project.We will make a Online Vot-
ing poll website for our project.Online Voting system is a poll system website
which people can register vote of their choices.We will make this website using
html,css,php and mysql.We will make the website for real life uses and implement
all the feature that will need to make easier for user to vote.The Poll system will
be used for university election,club election and many more.the voter register
are dicult to accommodate among others. Over the last few years some elec-
tion observers have suggested the introduction of electronic voting at the state
and federal levels. The online voting system mainly addresses the voting phase.
Electronic voting process using the online voting system should be cheaper than
the present paper-based system been used by The Independent National Elec-
toral Commission (INEC). Online voting is an electronic way of choosing leaders
via a web-driven application. The advantage of online voting over the present
manual system is that the voters have the choice of voting at their own free
time and reduced congestion. It also minimizes on errors of vote counting. The
individual votes are submitted in a database that can be queried to nd out
who the aspirants for a given post have the highest number of votes.With the
online voting system, a voter can use his/her voting right online without any
diculty. He/she has to register as a voter rst before being authorized to vote.
The registration should be done prior to the voting date to enable data updates
on the database.   
#### 1.1 Purpose   
Online Voting System is a system which enables all citizens to cast their vote
online. The purpose is to increase the voting percentage across the country,
as in the present system people have to visit the booth to cast their vote and
those people who live out of their home town are not able to cast vote during
the elections. So due to this the voting percentage across the country is very
less. Through this software those people who live out of their home town will
also be able to cast their votes as this system is online.And this software is on
a block-chain platform so it's secure, immutable and cannot be manipulated.   
#### 1.2 Intendent Audiance   
This SRS is an easy guide for the developers (us), the professor who can act
as our client and the project managers. It will help in building the application
with the flow and also provide a clear vision of the application before we actually
start making the application. The SRS has been divided into dierent chapters
and further into sub-sections to make it easy for each audience to develop an
understanding of the details and aims of the software. Chapter 1 is typically
related for the client and the developers to understand the development stages
of the application. It provides the general overview and puts on path on what
do we have to achieve. Chapter 2 is related to the overall description of the
application which provides the dierent interfaces, and the platforms to be used
in app development. Hence it concerns to the developers and project managers
but somehow the clients are also involved because the application developed
should be compatible with their systems. Other remaining chapters related to
the development side which includes the details of requirements, the look pf the
application (interfaces), safety and security constraint.   
#### 1.3 Intended Use   
The three main users of this system would be:    
                                                                                                                                                                                                                                         
  *  Administrator: Creates the voting lobby, sets lobby to public or private, adds candidates to lobby, and
sets the date and time the voting period will end. Administrators can vote
during the voting period.                                                                                                                                
* Voter: Joins lobby of choice with associated Meta Mask wallet, receives voting token upon registration, votes before time ends.   
* Candidates: Added to lobby by administrator by wallet address, tokens are
received by this address during voting phases, candidates can vote. However other stakeholders could be a maintenance person, a development team top provide updated versions to meet the changing requirements with time and also to make the application compatible with existing common machines. A technical expert would be required to troubleshoot the bugs that might occur when the system and been deployed and implemented.       
#### 1.4 Product Scope   
In the 21st century the archaic methods of voting worry us, therefore, building
a simple web application is not preferable for this purpose because the votes
can be changed, the voting rules can be changed and the trust of the voters is
lost. For these reasons we are revolutionizing the voting process.An e-voting
App is not only secure from corruption, but also provides strong resistance to
hacking and other Cyber crimes. It can be built within the given time frame
and budget.The most important factor of this application is that not even the
programmers can alter the votes once submitted by voters. It is easy to log
into, feasible and easy to use, transparent, audible { the core problems of the
prevailing voting systems.   
#### 1.5 Risk Denition   
But online voting is far from dead in the water. Using the Internet is also much
safer for some parts of the voting process, like registration, casting, and collecting votes. New techniques to improve the integrity,security, and anonymity of online voting systems are under development. For example, cryptographic features capable of verifying that votes have been recorded, counted, and declared accurately could be implemented separately from the computer hardware and software that is actually collecting those votes. Such approach could be a game-changer. Enabling anatomized verication of votes collected via divers and comparatively insecure devices such as smartphones. For the digital generation, unsupervised polling via mobile devices may be the "killer app" of E-voting. For that to become a reality, device security will still need to be strengthened. Bio metrics (such as ngerprint scanning) and two-factor authentication (such as when a bank requires a customer to enter both a password and a code sent to his or her mobile phone) could help solve these issues. Beyond enhanced security and audit ability, greater public acceptance of and trust are also essential.      
# Chapter 2    
### Overall Description   
Online Voting is a web-based voting system that will help to manage elections
easily and securely. This voting system can be used for casting votes during the
elections held in colleges, etc. In this system the voter do not have to go to the
polling booth to cast their vote. Users can use their personal computer to cast
their votes.Online voting system is a poll system website which user can register
vote of their choices.We will make the website using html,css,php and mysql.
We will make the website for real life uses and implementation all the feature
that will need to make easier for user to vote.The poll system will be used for
university election,club election and many more. There is a database which is
maintained in which all the name of the voters with their complete information
is stored. The voter is assigned voter ID with which he/she can use to login to
the system and cast his/her vote. If invalid/wrong details are submitted, then
the person is not registered to vote. Once the user logs in, they will be provided
with a Password which has to be entered by the user before casting his/her
vote. The password will be destroyed after casting of their respective vote. The
advantage of online voting is that the voters have the choice of voting at their
own free time and there is reduced congestion. It also minimizes on errors of
vote counting. The individual votes are submitted in a database which can be
queried to nd out who of the aspirants for a given post has the highest number
of votes.   
#### 2.1 User Classes and Characteristics   
##### Feature of online voting system:   
   *  Admin Panel.  
*  Voter Panel.   
*  Candidate Panel.   
*  Ask Question.   
*  View Election Result.   
*  User Registration.    
*  Login / Logout.    
*  CV Edit.    
*  Account Update.    
*  Generate Id and Password.    
*  Online Vote.   
1. **Admin Panel:** Here, Admins have the full control over the application.
They manage the whole system and all the information like add, update, delete
the Voter and Candidates registrations etc.  
2. **Voter Panel:** Here, the Voters can create, update account, add personal
information, can see the selected candidates, ask question etc.   
3. **Candidate Panel:** Here, the Candidates can Create/update account,
update CV, add/edit Promises, answer questions etc.   
4. **View election result:** This functionality provides Voters to see the
voting result.   
5. **User registration:** That system will be used by the users who have
been registered to the system.Main actor of the registration operator is the
voter.The registration operator is approved by the admin panel.    
6. **Login/Logout:** All of the system users login to system by their user ids
and password.All of the users are the main actor of this use case.   
7. **CV edit:** This function provides the Election candidate to edit his CV
information on his own prole.The election candidate is the main actor of that
functionality.   
8. **Account update:** By using the election candidate may change his password that enters the system.The main actor of this use case is the Admin.   
9. **Generate Id and Password:** By using this function Admin will
generate a password which will be used at voting operation by the voters.Main
actor of this operation is Admin.   
10. **Online vote:** This is the main function of the system that provides online
voting for the users.The main actor is the voter(user) and votes are collected in
the database.    
#### 2.2 User Needs   
Online Voting has being used in lots of countries with the development of the
government technologies in the past years. Generally in these countries the
electronic voting is supervised by the presence of the independent electoral au-
thorities. The specic electronic voting machines are used at polling stations
for the voting operation.At this time, it would not be legally and practically to
develop a comprehensive remote Internet voting system that would completely
replace the current paper process used for voter registration, voting, and the
collection of initiative, referendum and recall petition signatures. To achieve the
goal of providing voters with the opportunity to cast their ballots at any time
from any place via the Internet, this task force believes that the elections process
would be best served by a strategy of evolutionary rather than revolutionary
change.    
#### 2.3 Operating Environment    
We are gonna use HTML, CSS, PHP and Mysql for the website. In this project
we choose PHP framework for the website.We will make database for admin and
user to create account in the website and login to vote their choice.It will have
register system,login system,dierent page for admin panel.Admin can view the
poll to see which nominees are winning and how many vote each of them got.User
can register and vote their particular choices of their nominee .Each of them can
voter only one of the nominee. For this Project we will need, knowledge Of basic
understanding Of HTML, CSS, Xampp and PHP.    
   *  Operating System : Windows and Linux operating system.   
* Framework: Django.   
* Design(frontend): HTML.    
* Programming language(backend): PHP.   
* Database Conguration: MySQL.    
#### 2.4 Constraints    
There are a few inevitable limitations that have been taken into consideration
when creating the online voting system web application and amongst them some
of which includes:     

* Use of English language only (US and UK English), no support for multiple
languages.    
* Availability of internet connection is required. As it is a web-based app it
cannot be used oine because of the continuous input of data of the users.
Any form of internet problems may disable the online payment methods.    
* Less chances of the maintenance of storing the backup information.   
* Possibilities of Cyber attacks by Cyber criminals.   
* Possible technical problems endured during online payments.   
* Security Concerns.   
#### 2.5 Assumptions   
   * The end user knows English and have basic knowledge of computer.    
* Roles and tasks are pre-dened.    
* The voting results will be managed and calculated by the Block chain.   
* Administrator is created in the system already.    
       
