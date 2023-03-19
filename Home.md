# 1 Introduction

## 1.1 Purpose
The SRS document is intended for the future FPA of the software. It will be necessary for them to read this document and understand what they will be able to do and what they will not be able to do.

## 1.2 Extent
The solution addresses to student who wants to do erasmus and will have a software easy to use and to the Faculty Programme Administrators who will have all the informations at one place and not paper. The software name will be "School mobility" and will be at his first version when release : 1.0 .
This is a completly new solution because now, students will be able to register on their computer, to change their data when they want, and avoid problems such as lose the registration paper. it will simplify the work of the FPA, they will now see the number of registered students for their faculty on the software, if students took enough ECTS, keep the documents online so less place use, find a student and his documents with a search bar...

## 1.3 Definitions, acronyms and abbreviations

* FPA: Faculty Programme Administrators
* EOSM: European Office of Student Mobility 
* OS: Operating System
* API: Application Programming Interface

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
Explanation | Students 
Verification method | 
Priority [1-5] | 
Source/Origin | 



