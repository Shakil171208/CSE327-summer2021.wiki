\documentclass{article}
\usepackage[utf8]{inputenc}
\usepackage{setspace}
\usepackage{float}
\usepackage{soul}

\title{Online Voting System}
\author{shakil.ahmed09 }
\def\Company{Consultancy}
\onehalfspacing
\def\Institute{\textit{North South University}}
\def\Course{\textit{Dept. of Electrical and Computer Engeering}}
\def\Module{\textit{CSE327}}
\def\Docent{\textit{Section-4}}
\def\Assistant{\textit{Submitted to Md. Mushfique Anwar (MMA1)}}

\def\BoldTitle{Software Requirements Specification}

\def\Subtitle{for \\ Online Voting System \\}
\def\Authors{Prepared by \\ Shakil Ahmed (1712081042) \\ Sadia Iqbal (1713008042) \\ Maliha Afroz Mohona (1711561642) \\ Syed Hasan Raihan (1610851642) \\ Deep Saha (1612285642)} 
\def\Shortname{S.Ahmed \\ S.Iqbal \\ M.A.Mohona \\ S.H.Raihan \\ D.Saha}


\title{\textbf{\BoldTitle}\\\Subtitle}
\author{\Authors \\ \\ \\ \Institute\\ \Course\\ \Module\\ \Docent\\ \Assistant}

\date{7th, July 2021}

\begin{document}
\onehalfspacing

\maketitle
\titlepage
\tableofcontents
\newpage
\begin{table}[th]
\caption{\textbf{\large{Revision History}}}\vspace{.2in}
\centering
\begin{tabular}{|l|l|l|l|}
\hline
Revision & Date       & Author(s)         & Description                                                                                                                                            \\ \hline
1        & 06-07-2021 & S.Iqbal           & \begin{tabular}[c]{@{}l@{}}Chapter 1 -  Purpose, Intended Audience, \\ Intended Use, Product Scope, Risk Definition\end{tabular}                       \\ \hline
2        & 06-07-2021 & M.A.Mohona        & \begin{tabular}[c]{@{}l@{}}Chapter 2 - User Classes and Characteristics, \\ User Needs,Operating Environment, Constraints,\\  Assumptions\end{tabular} \\ \hline
3        & 06-07-2021 & S.Ahmed  & Chapter 3 – Functional Requirements                                                                                                                    \\ \hline
4        & 06-07-2021 & S.H.Raihan  \& D.Saha     &  \begin{tabular}[c]{@{}l@{}}Chapter 3 - Non Functional Requirements, \\ Appendices, Glossary\end{tabular}                                                                                                                \\ \hline
5        & 07-07-2021 &                   & Final Version                                                                                                                                          \\ \hline
\end{tabular}
\end{table}
\newpage

\section{Chapter 1}
\title{\textbf{\Large{Introduction}}}

Online voting will improve the proper way to keep information about votes it will enable the The Independent National Electoral Commission (INEC) to achieve its aim during the election. Since the relevant information needed will be available and accurate, this can enable them to achieve their target in eradicating and prevention of electoral mal-practices like rigging of election and other negating acts.We will make a Online Voting poll website for our project.We will make a Online Voting poll website for our project.We will make a Online Voting poll website for our project.Online Voting system is a poll system website which people can register vote of their choices.We will make this website using html,css,php and mysql.We will make the website for real life uses and implement all the feature that will need to make easier for user to vote.The Poll system will be used for university election,club election and many more.the voter register are difficult to accommodate among others. Over the last few years some election observers have suggested the introduction of electronic voting at the state and federal levels. The online voting system mainly addresses the voting phase. Electronic voting process using the online voting system should be cheaper than the present paper-based system been used by The Independent National Electoral Commission (INEC). Online voting is an electronic way of choosing leaders via a web-driven application. The advantage of online voting over the present manual system is that the voters have the choice of voting at their own free time and reduced congestion. It also minimizes on errors of vote counting. The individual votes are submitted in a database that can be queried to find out who the aspirants for a given post have the highest number of votes.With the online voting system, a voter can use his/her voting right online without any difficulty. He/she has to register as a voter first before being authorized to vote. The registration should be done prior to the voting date to enable data updates on the database.

\subsection{Purpose}

Online Voting System is a system which enables all citizens to cast their vote online. The purpose is to increase the voting  percentage  across the  country, as in  the present system  people have to visit the  booth to cast their  vote and those people who live out of  their home town are not able to  cast vote during the elections. So due to this the voting percentage across the country is very less. Through this software those people who live out of their home town will also be able to cast their votes as this system is online.And this software is on a block-chain platform so it’s secure, immutable and cannot be manipulated.

\subsection{Intended Audience}

This SRS is an easy guide for the developers (us), the professor who can act as our client and the project managers. It will help in building the application with the flow and also provide a clear vision of the application before we actually start making the application. The SRS has been divided into different chapters and further into sub-sections to make it easy for each audience to develop an understanding of the details and aims of the software. Chapter 1 is typically related for the client and the developers to understand the development stages of the application. It provides the general overview and puts on path on what do we have to achieve. Chapter 2 is related to the overall description of the application which provides the different interfaces, and the platforms to be used in app development. Hence it concerns to the developers and project managers but somehow the clients are also involved because the application developed should be compatible with their systems. Other remaining chapters related to the development side which includes the details of requirements, the look pf the application (interfaces), safety and security constraint.

\subsection{Intended Use}
The three main users of this system would be;
ADMINISTRATOR: Creates the voting lobby, sets lobby to public or private, adds candidates to lobby, and sets the date and time the voting period will end. Administrators can vote during the voting period. 
Voter: Joins lobby of choice with associated Meta Mask wallet, receives voting token upon registration, votes before time ends.
Candidates: Added to lobby by administrator by wallet address, tokens are received by this address during voting phases, candidates can vote. However other stakeholders could be a maintenance person, a development team top provide updated versions to meet the changing requirements with time and also to make the application compatible with existing common machines. A technical expert would be required to troubleshoot the bugs that might occur when the system and been deployed and implemented.

\subsection{Product Scope}

In the 21st century the archaic methods of voting worry us, therefore, building a simple web application is not preferable for this purpose because the votes can be changed, the voting rules can be changed and the trust of the voters is lost. For these reasons we are revolutionizing the voting process.An e-voting App is not only secure from corruption, but also provides strong resistance to hacking and other Cyber crimes. It can be built within the given time frame and budget.The most important factor of this application is that not even the programmers can alter the votes once submitted by voters. It is easy to log into, feasible and easy to use, transparent, audible – the core problems of the prevailing voting systems.

\subsection{Risk Definition}

But online voting is far from dead in the water. Using the Internet is also much safer for some parts of the voting process, like registration, casting, and collecting votes. New techniques to improve the integrity,security, and anonymity of online voting systems are under development. For example, cryptographic features capable of verifying that votes have been recorded, counted, and declared accurately could be implemented separately from the computer hardware and software that is actually collecting those votes. Such approach could be a game-changer. Enabling anatomized verification of votes collected via divers and comparatively insecure devices such as smartphones. For the digital generation, unsupervised polling via mobile devices may be the "killer app" of E-voting. For that to become a reality, device security will still need to be strengthened. Bio metrics (such as fingerprint scanning) and two-factor authentication (such as when a bank requires a customer to enter both a password and a code sent to his or her mobile phone) could help solve these issues. Beyond enhanced security and audit ability, greater public acceptance of and trust are also essential. 

\section{Chapter 2}

\title{\textbf{\Large{Overall Description}}}

Online Voting is a web-based voting system that will help to manage elections easily and securely. This voting system can be used for casting votes during the elections held in colleges, etc. In this system the voter do not have to go to the polling booth to cast their vote. Users can use their personal computer to cast their votes.Online voting system is a poll system website which user can register vote of their choices.We will make the website using html,css,php and mysql. We will make the website for real life uses and implementation all the feature that will need to make easier for user to vote.The poll system will be used for university election,club election and many more.  There is a database which is maintained in which all the name of the voters with their complete information is stored. The voter is assigned  voter ID with which he/she can use to login to the system and cast his/her vote. If invalid/wrong details are submitted, then the person is not registered to vote. Once the user logs in, they will be provided with a  Password  which has to be entered by the user before casting his/her vote. The password will be destroyed after casting of their respective vote. The advantage of online voting is that the voters have the choice of voting at their own free time and there is reduced congestion. It also minimizes on errors of vote counting. The individual votes are submitted in a database which can be queried to find out who of the aspirants for a given post has the highest number of votes.


\subsection{User Classes and Characteristics}

\textbf{\large{Feature of online voting system:}}

\begin{itemize}
    \item Admin Panel.
    \item Voter Panel.
    \item Candidate Panel.
    \item Ask Question.
    \item View Election Result.
    \item User Registration.
    \item Login / Logout.
    \item CV Edit.
    \item Account Update.
    \item Generate Id and Password.
    \item Online Vote.
\end{itemize}

    \textbf{\large{Admin Panel:}} Here, Admins have the full control over the  application. They manage the whole system and all the information like add, update, delete the Voter and Candidates registrations etc,

    \textbf{\large{Voter Panel:}} Here, the Voters can create, update account, add personal information, can see the selected candidates, ask question etc.
    
    \textbf{\large{Candidate Panel:}} Here, the Candidates can Create/update account, update CV, add/edit Promises, answer questions etc.
    
    \textbf{\large{View election result:}} This functionality provides Voters to see the voting result.
    
    \textbf{\large{User registration:}} That system will be used by the users who have been registered to the system.Main actor of the registration operator is the voter.The registration operator is approved by the admin panel.
    
    \textbf{\large{Login/Logout:}} All of the system users login to system by their user ids and password.All of the users are the main actor of this use case.
    
    \textbf{\large{CV edit:}} This function provides the Election candidate to edit his CV information on his own profile.The election candidate is the main actor of that functionality.
    
    \textbf{\large{Account update:}} By using the election candidate may change his password that enters the system.The main actor of this use case is the Admin.
    
    \textbf{\large{Generate Id and Password:}} By using this function Admin will generate a password which will be used at voting operation by the voters.Main actor of this operation is Admin.
    
    \textbf{\large{Online vote:}} This is the main function of the system that provides online voting for the users.The main actor is the voter(user) and votes are collected in the database. 
    
\subsection{User Needs}
Online Voting has being used in lots of countries with the development of the government technologies in the past years. Generally in these countries the electronic voting is supervised by the presence of the independent electoral authorities. The specific electronic voting machines are used at polling stations for the voting operation.At this time, it would not be legally and practically to develop a comprehensive remote Internet voting system that would completely replace the current paper process used for voter registration, voting, and the collection of initiative, referendum and recall petition signatures. To achieve the goal of providing voters with the opportunity to cast their ballots at any time from any place via the Internet, this task force believes that the elections process would be best served by a strategy of evolutionary rather than revolutionary change.


\subsection{Operating Environment}

We are gonna use HTML, CSS, PHP and Mysql for the website.
In this project we choose PHP framework for the website.We will make database for admin and user to create account in the website and login to vote their choice.It will have register system,login system,different page for admin panel.Admin can view the poll to see which nominees are winning and how many vote each of them got.User can register and vote their particular choices of their nominee .Each of them can voter only one of the nominee. For this Project we will need, knowledge Of basic understanding Of HTML, CSS, Xampp and PHP.

\begin{itemize}
    \item Operating System : Windows and Linux operating system.
    \item Framework: Django
    \item Design(frontend): HTML
    \item Programming language(backend): PHP
    \item Database Configuration: MySQL.
\end{itemize}

\subsection{Constraints}

There are a few inevitable limitations that have been taken into consideration when creating the online voting system web application and amongst them some of which includes,

\begin{itemize}
    \item Use of English language only (US and UK English), no support for multiple languages.
    \item  Availability of internet connection is required. As it is a web-based app it cannot be used offline because of the continuous input of data of the users. Any form of internet problems may disable the online payment methods.
    \item Less chances of the maintenance of storing the backup information.
    \item Possibilities of Cyber attacks by Cyber criminals.
    \item  Possible technical problems endured during online payments.
    \item Security Concerns.
\end{itemize}

\subsection{Assumptions}

\begin{itemize}
    \item The end user knows English and have basic knowledge of computer.
    \item Roles and tasks are pre-defined.
    \item The voting results will be managed and calculated by the Block chain.
    \item Administrator is created in the system already.   
\end{itemize}

\section{Chapter 3}

\title{\textbf{\Large{Requirements}}}\vspace{.2in}

\title{\textbf{\Large{Specific Requirements}}}\vspace{.3in}

There are mainly two type of Requirements.
\begin{itemize}
    \item Functional Requirements
    \item Non Functional Requirements
\end{itemize}

\subsection{Functional Requirements}

\textbf{Authorize Actor:} 

This use case  is  the starting point for any interaction with the information system.  It  is  a general use case specialized for organizers, i.e. "Authorise organiser" and users i.e. "Authorise user". Manage  Electors:The fundamental assumption  of  this system use case is that almost all citizens above a certain age should be able to participate in the election procedure. It  is  practically infeasible for election organisers to manually enter all electors into the system. The system should thus be able to import an electronic  list  of  electors. Manage  Parties: This system use case is purely operational and is not directly linked to any business use case of our voting model.\vspace{.2in}

\textbf{Manage Candidates:} 

This system will manage the candidates participating for the elections.\vspace{.2in}

\textbf{Preview Ballots:}

This use case provides the ability to anyone to preview the electronic ballots for any election.\vspace{.2in}

\textbf{Provide Party Info:}

This use case can  be available either  before the  voting procedure  or  during the actual voting.\vspace{.2in}

\textbf{Cast Vote:} 

This is an important use case as it is the crux of our decentralized E-voting systems it poses the major part of the problems with regards to security.\vspace{.2in}

\textbf{Tally Votes:}

This system use case deals with the final tally calculation.\vspace{.2in}

\title{\textbf{Normal Interactive Mode:}}

The application has three types of users. The normal user: The Voters, who want to vote the respective candidates by their choosing and The Candidates, who want to get elected. Lastly The Admin users or the super keys.\vspace{.2in}

\title{\textbf{\large{System Features:}}}\vspace{.3in}

\title{\textbf{\large{\ul{Sign-up:}}}}

As a user,
I want to register my identity So that I can use all the features of this web application.\vspace{.2in}

\title{\textbf{\large{Confirmation:}}}

\begin{itemize}
    \item Voter needs to enter the system homepage and clicks the "register now" button.
    \item Voter has to input of his/ her identity (user id, full name, email, password, phone no, address, age, gender, etc.).
    \item Voter also needs to uploads a picture for Voter Identity Card (VID).
    \item If the registration information doesn’t match all the criteria, the voter won’t be able to register.
    \item After the registration, the voter will get a confirmation email to the provided email.
    \item Voter can also be signed up through a google/ Facebook account, but have to verify after registration.
    \item After successful registration, the voter can avail themselves of the designated features of the web application.
\end{itemize}

\title{\textbf{\large{\ul{Login:}}}}

As a user,
I want to login So that I can use the services of the application.\vspace{.2in}

\title{\textbf{\large{Confirmation:}}}

\begin{itemize}
    \item In the sign-up process, a voter has to give one unique user id and a strong password.
    \item Voter have to input the correct user id and password to login.
    \item If the voter inputs the wrong id/pass, they won’t be able to login.
    \item Voter can click forget password button to get a new password if he/she forgot the current one.
\end{itemize}

\title{\textbf{\large{\ul{Update Account:}}}}

As a user,
I want to have the opportunity to update my account if I need to change anything from my profile.\vspace{.2in}

\title{\textbf{\large{Confirmation:}}}

\begin{itemize}
    \item Voters can add all the basic information to their profile.
    \item Voter can add several issues/problems to their profile.
    \item Voters can edit their profile manually.
    \item Voters can upload/update his/her profile pictures.
    \item Voter can reset password through email or phone number.
\end{itemize}

\title{\textbf{\large{\ul{View Candidate's Information:}}}}

AS a User,
I want to check candidate's information so I can choose myself whom to vote.\vspace{.2in}

\title{\textbf{\large{Confirmation:}}}

\begin{itemize}
    \item Voter selects the candidate from candidate list by mouse clicking.
    \item Voter clicks on the candidate’s profile link to check their profile.
    \item Voter can reach the general information about the candidates clicking their CV link.
\end{itemize}

\title{\textbf{\large{\ul{Ask Question to A Candidate:}}}}

As a User, 
I want to have the opportunity to ask question to the candidates to know about them and their aim.\vspace{.2in}

\title{\textbf{\large{Confirmation:}}}

\begin{itemize}
    \item Voter can view questions/answers by clicking the "Questions/Answers" link.
    \item Voters can also writes their question on the text field.
    \item Voter can sends his question by pressing "Send Question" link.
\end{itemize}

\title{\textbf{\large{\ul{Vote Online:}}}}

As a User,
I want to use this System to vote online, so that I don't have to go to the voting centre for offline voting.\vspace{.2in} 

\title{\textbf{\large{Confirmation:}}}

\begin{itemize}
    \item Voter gets a hash password from the Election supervisor.
    \item Voter fills the Voter Identification Number (VIN), password and hash password areas.
    \item Voter press “log in” button.
    \item If the login operation is not verified the system prompts an error message and returns to login page.
    \item If login operation is verified, The system will prompt the list of parties/candidates.
    \item Voter presses the "vote" button for voting process.
    \item If the operation is successful, voter marked as “ Online Voted” by the system and System automatically returns to the log in page.
\end{itemize}

\title{\textbf{\large{\ul{View Election Results:}}}}

As a User,
I want to view the Election results so that I can check if my elected candidate won the election or not.\vspace{.2in}

\title{\textbf{\large{Confirmation:}}}

\begin{itemize}
    \item Voters can view the election results by clicking the "Election Results" link.
    \item Voters can choose specific Election field and press click on button "show results".
    \item The system displays the required information according to the selected choices.
\end{itemize}

\title{\textbf{\large{\ul{Open Candidate Account:}}}}

As a Candidate User,
I want to open an account on this application so that I can use this service to participate in the election as a Candidate.\vspace{.2in} 

\title{\textbf{\large{Confirmation:}}}

\begin{itemize}
    \item Candidate can selects on “Create Candidate Accounts” from menu.
    \item Candidate opens a new form for every official Candidate.
    \item Candidate the form according to candidate’s information.
    \item Candidates presses on “Generate password” button.
    \item System creates an account and password for that candidate
    \item Candidate then need to finishes the task by pressing on "Finish" button.
\end{itemize}

\title{\textbf{\large{\ul{CV Add/Edit (Candidate:}}}}

As a Candidate User,
I want to add/edit my CV so that the voter can see my CV.\vspace{.2in}

\title{\textbf{\large{Confirmation:}}}

\begin{itemize}
    \item Candidates can go to their user profile where there is a link called “View And Edit CV”.
    \item The Candidate can click the "View And Edit CV" link to edit his/her CV.
    \item The Candidate edits his/her CV using the free editing template.
    \item The Candidate clicks "Save And Return" option to save the changes and return to his/her profile.
\end{itemize}

\title{\textbf{\large{\ul{Add /Edit Promises:}}}}

As a Candidate User,
I want to add/edit my promises so that the Voters can check what promises I will fulfill if I get elected.\vspace{.2in}

\title{\textbf{\large{Confirmation:}}}

\begin{itemize}
    \item Candidates can go to their user profile where there is a option called "Add Or Edit Promises".
    \item The Candidate can click the "Add Or Edit Promises" link to add/edit his/her promises.
    \item The system opens a new page that contains the candidate’s promises with data in it if any in edit mode.
    \item The Candidate clicks "Save And Return" button to save the changes and return to his/her profile.
\end{itemize}

\title{\textbf{\large{\ul{Read / Answer Questions:}}}}

As a Candidate User,
I want to read / answer to the Voter questions so that I clear any issue / confusion if they have any.\vspace{.2in}

\title{\textbf{\large{Confirmation:}}}

\begin{itemize}
    \item Candidates can go to their user profile where there is a option called "Questions.
    \item The system opens a new page that contains the questions from the voters.
    \item The Candidate can clicks on the questions to read and answer it on the provided answer text box if there are any.
    \item The Candidate clicks ”Reply and send” to save and send answers of the questions.
    \item Candidate clicks on “Return” button to return to his/her profile.
\end{itemize}

\title{\textbf{\large{\ul{Admin User:}}}}

As an Admin user,
I want to have full control over the application So that it will be helpful to manage for the authorized admin users.\vspace{.2in}

\title{\textbf{\large{Confirmation:}}}

\begin{itemize}
    \item An authorized login option full name, ID and password.
    \item An email Notification over every login.
    \item  A stop request option where the admin has to specify the number of requests, after that the request will be stopped until the admin finish previewing every request.
    \item Specific id generates for every Voters as well as Candidates.
    \item Filter/update option for every registered Voters.
    \item Ban user (both Voter and Candidate) option for violation rules.
\end{itemize}

\subsection{Non Functional Requirements}

 \subsubsection{Performance Requirements:} 
 
 1.Response time of e-vote should be less than 5 seconds most of the time. Response time refers to the time that the user should wait for before getting a response from the system after querying it. 
 
 2.E-vote shall show no visible deterioration. 
 
 3.E-voting system server will be down for 2 hours after every 12 hours of continuous run-time for maintenance and shall only be up and running during voting periods. 
 
 4.Votes will be updated on to the platform within 10 seconds of entering and conforming the vote and a conformation shall be provided within the next minute. 
 
 5.E-vote shall support up to a million voters at a time.\vspace{.2in}
 
 \subsubsection{Safety Requirements}

\begin{itemize}
    \item To prevent data loss just in case of system failure, the results of votes that are polled till then need to be saved in database.
    \item In case ECA detects any security problem within the system, he should be ready to pack up the system and stop all connection to the server immediately to preserve already polled votes.
    \item The system must be capable of recovering itself from previous crashes and retain the voting process.
    \item The system ought to warn ECA users regarding the malfunction of the system.
    \item Votes must only be placed once by each voter.
    \item Votes may not be altered in any way, shape or form.
    \item Voting rules are to be immutable, even to the admin of E-vote Security.
\end{itemize}
 
 \subsubsection{Security Requirements}
 
\begin{itemize}
    \item Since our E-voting system is based on block-chain, it provides an exceptional level of security since the technology is decentralized in nature and therefore does not rely on one central point of control. It is a digital ledger of transactions with every device having a complete copy of the data. A lack of a single authority makes the E-voting system fairer and considerably more secure. Instead of depending on a central authority to securely transact with other users, our E-voting system utilizes innovative consensus protocols across a network of nodes, to validate votes and record them in a manner that is incorruptible. Since the data is saved on multiple devices, it is extremely secured even if one or two devices malfunction. 
    \item The records transaction between client and server must be encrypted the use of SSL technology.
    \item All the passwords that are generated or popular must be saved in database in an encrypted form.
    \item To forestall assaults the system need to generate random phrase and ask the user to enter it efficiently for more than one try.
\end{itemize}

\textbf{Reliability}

\begin{itemize}
    \item The online voting system shall be enough to have high degree of fault tolerance for example if there is an invalid entry, system should not crash and shall identify the invalid input and produce a suitable error massage
    \item The Online voting system shall be able to recover from hardware failure
    \item The Online voting system shall impose a successful voter determination strategy in order to determine a successful votes to avoid multi voting
    \item The Online Voting system should available during the voting hours of the voting day
\end{itemize}

\textbf{Integrity}

Administrator should be authenticated before having the access to system

\textbf{Scalability}

The system should be able to expand to meet future needs of the organization and still able to serve the purpose for which it was built.

\textbf{Usability}
\begin{itemize}
    \item Users should be able to understand the menu and options provided by the system
    \item The system should provide an easy to use interface so that the users do not strain to interact with the system
\end{itemize}
\textbf{Availability and accessibility}

The system should be able to running whenever needed

\textbf{Inter-Operability}

The system should be able to work with other existing system. I should ensure backward and forward compatibility.

\subsubsection{Error Handling}

Any type of errors should be automatically detected and fixing must be immediate. However, if few unexpected errors occur an error message will be provided to keep the user interested and engaged with the website rather than leaving them. Also using prompts to take them back to other areas of the site will be included. Personalized error messages will be provided to make them part of the website to keep the users logged in.

\appendix
\section{Appendix}
\textbf{\Large{\hspace{.33in} Glossary}}

\textbf{SRS:} A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.\vspace{.2in}

\textbf{NID:} The National Identity Card (NID) is a compulsory identity document issued to every Bangladeshi citizen upon turning 18 years of age. The NID is a government issued photo ID just like the Bangladeshi Driver’s licence, which is also a bio-metric, microchip embedded, smart identity card. The NID is required by Bangladeshi citizens for multiple essential public services, such as obtaining utility connections, as well as private services, such as opening bank accounts, in Bangladesh.

\end{document}
