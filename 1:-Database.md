# Database structure
The back end database consists of 10 tables describing the objects used in the system and the relationship between them. The tables describing the objects map directly to corresponding SSJS Classes in the '/ccms_asp/engine/classes/' namespace.

Create a database called `ccms`.

## Content
The Content table holds metadata that applies to all ContentInstance objects associated with a given Content object. The Content table entries are abstracted to the controller `\ccms_asp\engine\classes\Content.asp` code. 

The following fields are defined. :

 - `id` - auto-increment primary key.
 - `name` - required string name of the Content object 
 - `description` - optional longer string description of the Content object 
 - `created_user` - optional int, user who originally create the Content object. 
 - `created_date` - required datetime, creation time of the Content object
 - `updated_user` - optional int, user who last updated the Content object
 - `updated_date` - optional datetime, last updated date of the Content object
 - `start_date` - optional datetime, valid from date of the Content object. It should not be displayed before this date.
 - `end_date` - optional datetime, valid until date of the Content object. It should not be displayed once this date is passed this date.
 - `auth_group` - optional int, proposed foreign key, will be used when user permission groups are implemented
 - `content_type` - optional int, foreign key to a content type ID

Note that most of these fields should probably not allow NULL. This is to do...

### SQL
The create SQL is as follows. You can adapt the field length as needed:


```sql
USE [ccms]
GO
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[content](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[name] [varchar](50) NOT NULL,
	[description] [varchar](255) NULL,
	[created_user] [int] NULL,
	[created_date] [datetime] NOT NULL,
	[updated_user] [int] NULL,
	[start_date] [datetime] NULL,
	[end_date] [datetime] NULL,
	[updated_date] [datetime] NULL,
	[auth_group] [int] NULL,
	[content_type] [int] NULL
) ON [PRIMARY]
GO
```


# Required default content







