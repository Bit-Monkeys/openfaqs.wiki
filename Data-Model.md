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
	* QuestionText varchar(max) 
	* Votes int 
	* CreatedDate datetime 
	* ModifiedDate datetime 


## Tag 

	* TagID int PK 
	* Tag varchar(50) 

## QuestionTag (Association Table) 

	* QuestionID int FK 
	* TagID int FK 

## QuestionComment
 
	* QuestionID int FK 
	* UserID int FK 
	* Comment textfield(max) 
	* CreatedTime datetime 
	* ModifiedTime datetime 

## Answer 

	* AnswerID int PK 
	* QuestionID int FK 
	* UserID int FK 
	* Answer varchar(max) 
	* Votes int 
	* CreatedTime datetime 
	* ModifiedTime datetime 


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

	
## QuestionVotes 

	* UserID int FK 
	* QuestionID int FK 
	* Value int
	
## AnswerVotes 

	* UserID int FK 
	* AnswerID  int FK
	*Value int