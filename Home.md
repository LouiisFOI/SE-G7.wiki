# 1 Introduction

## 1.1 Purpose
The SRS document is intended for the future FPA of the software. It will be necessary for them to read this document and understand what they will be able to do and what they will not be able to do.

## 1.2 Extent
The solution addresses to student who wants to do erasmus and will have a software easy to use and to the Faculty Programme Administrators who will have all the informations at one place and not paper. 
The software name will be "School mobility" and will be at his first version when release : 1.0 .
This is a completly new solution because now, students will be able to register on their computer, to change their data when they want, and avoid problems such as lose the registration paper. it will simplify the work of the FPA, they will now see the number of registered students for their faculty on the software, if students took enough ECTS, keep the documents online so less place use, find a student and his documents with a search bar...

## 1.3 Definitions, acronyms and abbreviations

* FPA: Faculty Programme Administrators
* EOSM: European Office of Student Mobility 
* OS: Operating System
* API: Application Programming Interface
* FR: Functional requirements
* NFR: Non-functional requirements

## 1.4 References


## 1.5 Document structure
The rest of the document is a description of the software in 5 points.
* 1- Introduction
* 2-General description
* 3- Functional requirements 
* 4-Non-functional requirements
* 5-Screenshots 

# 2 General description

## 2.1 Product perspective 
The software is not a part of another system. He is fully independant. It will not use any API or web services. The software will be created from the beginning.

## 2.2 Product features
Functions: | Description of what the function will do:
-|-
Register | This function will allow students to create an account to the software
Log in | This function will allow students to log on the software and have their documents and information.
Apply for a faculty | This function will allow students to apply for a faculty
Search a student | This function will allow FPA to search a student who applied and see his documents
number of faculty in unversity | This function will tell how many faculty there is in a university
Number of applied for a faculty | This function will tell how many students have applied for a faculty
All document good | This function will tell if a student have gave all the documents required

## 2.3 User characteristics
There will be 3 types of roles:
* ### Administrator 
-The administrator will have all the permissions: see all students registered and their informations, see all university faculties, edit data
* ### FPA
-The FPA will be able to see the students who applied in their university, their data, accept students or reject them
* ### Students
-The students will be able to apply to the faculty, to add their data 

## 2.4 Limitations 
The software will need to work constantly, it will be needed to be host on a server which is constantly active. It's better if you can host yourself the server to avoid problems like have the informations steal. The software will need to work in all faculties so it has to work everywhere in the world.

## 2.5 Assumptions and dependency
The software will be independent of any API and will normally not be impacted by any exterior event.

## 2.6 The rest

# Functional requirements 

Identifier | FR-01
-|-
Claim | the system will allow to show data information of a user
Explanation | FPA must restrict access to sensitive data of the students ( personnal informations, faculty request documents). Only authorized persons( FPA and administrators) will be able to search for a student information
Verification method | giving a search bar to FPA, search a student with his name or ID and have access to his data. Verify students don't have access to the search bar 
Priority [1-5] | 1
Source/Origin | FPA


Identifier | FR-02
-|-
Claim | the system will allow a student to write his information
Explanation | Students have to write their data before apply for a faculty. They need a tool to write their informations and sign the documents (motivation letter, university choice of student).
Verification method | When students have entered their data, we will be enable to see it with the search bar. 
Priority [1-5] | 1
Source/Origin | Students

Identifier | FR-03
-|-
Claim | The system will enable students to create report
Explanation | Students can have problems or just question about the software. They need a tool to make report and only FPA or administrators can read it and answer it.
Verification method | Log in as a student and try to make a report. The FPA can read it and answer and the student can read the answer.
Priority [1-5] | 3
Source/Origin | Student

Identifier | FR-04
-|-
Claim | The system will enable to see which faculty or university draw the most interest to students
Explanation | Statistics can be use to understand which faculty is attractive and which one is not, these statistics can be used to help them increase their attractivity.
Verification method | Look at the number of students who have put a faculty in their wish list
Priority [1-5] | 4
Source/Origin | FPA

Identifier | FR-05
-|-
Claim | the system will enable a student to log in and log out
Explanation | The students will need to connect several times, they will therefore need a system of log in to recover their data every time they log. They will also be able to log out 
Verification method | try to connect to the software with a student account, add some data, log out, log in and find if you're data have been saved.
Priority [1-5] | 1
Source/Origin | student, FPA

Identifier | FR-06
-|-
Claim | the system will allow student to apply for a faculty 
Explanation | The students have to chose 3 faculty and put them on their wishlist with a preference order. The system will have a document where the students will have to choose what is their wish 1, wish 2 and wish 3 on the list of all faculties to apply.
Verification method | With a student test account, try to apply to some faculties, and then, with an FPA account of the faculty, see if the request of the student worked well. 
Priority [1-5] | 1
Source/Origin | students

Identifier | FR-07
-|-
Claim | The system will enable an FPA to accept or deny a student
Explanation | When a student has apply to a faculty, the FPA of the faculty have to accept or deny the student and have access to his documents, to read the motivation letter, be sure everything is ok.
Verification method | Apply in a faculty with a test account and see if the FPA can accept or deny the student and see his documents.
Priority [1-5] | 1
Source/Origin | FPA

Identifier | FR-08
-|-
Claim | The system will tell to a student if he has filled out all his documents
Explanation | Before applying in a faculty, students have to fill all their documents(motivation letter, verification of ECTS and academic records). Students will not be able to apply for faculties if all their documents are not fill.
Verification method | try apply to faculties with only 1 document fill.
Priority [1-5] | 1
Source/Origin | students

## 3.1 Dynamics of request realization
All the Functional requirements which are needed to make the software work (Priority 1) will be add at the beginning of the software.
The Functionnal requirements with priority 3, 4 or 5 will be implemented in future update of the software.

# 4 Non-functional requirements
* NFR-01 - The system will interact with the user via a graphical interface.
* NFR-02 - The system will have instructions to help students fill documents.

## 4.1 Software layout 
The software is intended to be use by not only people who are in computers so there must be a graphical interface for normal people. The software is made for professional purpose, so it must follow a formal/corporate graphical interface style.

## 4.2 Usability of software 
For every faculty in a different country, the software will need to be translate in the language of this country. Instructions to help students for filling the documents can be write at the top of the page of each documents.

## 4.3 Software performance
The system will need to support multiple connections at the same time, and store the data of all the students. There will be no need of big performance, but mostly place for data.

## 4.4 Software execution and environment
There's no requirements.

## 4.5 Security and privacy
The data of students must not be hacked. The FPA accounts need to be very secure and have to be well test during the test phase. Difficult password will be required.

## 4.6 The rest 

# 5
![image](https://user-images.githubusercontent.com/126665299/226205764-2fd85f3f-b39e-44d1-b8cb-82a3b447431c.png)


