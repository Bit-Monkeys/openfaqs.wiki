# Web Application Data Model 

## User 

	* UserID int PK 
	* UserName varchar(50) UNIQUE 
	* FirstName varchar(50)
	* LastName varchar(50) 
	* Email varchar(50) UNIQUE 
	* Password varchar(max) 
	* Created datetime 
	* Modified datetime 

## UserSettings 

	* UserSettingsID int PK 
	* UserID int FK 
	* isAdmin boolean 

## UserBadge (Association Table) 

	* UserID int FK 
	* BadgeID int FK 

## Question 

	* QuestionID int PK 
	* UserID int FK 
	* Title varchar(200) 
	* Question varchar(max) 
	* Votes int 
	* Created datetime 
	* Modified datetime 


## Tag 

	* TagID int PK 
	* Tag varchar(50) 

## QuestionTag (Association Table) 

	* QuestionID int FK 
	* TagID int FK 

## QuestionComment

	* QuestionCommentID int PK 
	* QuestionID int FK 
	* UserID int FK 
	* Comment varchar(max) 
	* Created datetime 
	* Modified datetime 

## Answer 

	* AnswerID int PK 
	* QuestionID int FK 
	* UserID int FK 
	* Answer varchar(max) 
	* Votes int 
	* Created datetime 
	* Modified datetime 


## AnswerComment 

	* AnswerCommentID int PK 
	* AnswerID int FK 
	* UserID int FK 
	* Comment varchar(max) 
	* Created datetime 
	* Modified datetime 

## SiteSettings 

	* isPublic 

## Badge

	* BadgeID int PK 
	* Description varchar(50) 
	* Avatar blob 

## Votes (Logs Votes to prevent double voting)

	* UserID int 
	* QuestionID int 
	* AnswerID int 