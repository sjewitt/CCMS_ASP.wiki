# Database structure
The back end database consists of 10 tables describing the objects used in the system and the relationship between them. The tables describing the objects map directly to corresponding SSJS Classes in the '/ccms_asp/engine/classes/' namespace. This table does not need to be populated during the initial setup of the system.

Create a database called `ccms`.

## `content` table
The `content` table holds metadata that applies to all ContentInstance objects associated with a given Content object. The `content` table entries are abstracted to the controller `\ccms_asp\engine\classes\Content.asp` code. 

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

## `content_version` table
The `content_version` table holds data representing each ContentInstance object. Currently, each save will generate a new ContentInstance object, therefore generating an audit trail of all edits. This is currently less than ideal because the initial instance never has content... And also the creation of a new instance should only be automatic if the current user permissions DO NOT allow STATE_CHANGE. This is to do.

The `content_version` table entries are abstracted to the controller `\ccms_asp\engine\classes\ContentInstance.asp` code. 

 - `id` - auto-increment primary key.
 - `content_id` - required foreign key (though not enforced) associating this `content_instance` with its containing `content`.
 - `version_id` - required int indicating this `content_instance` version number. This is controlled by the associated code.
 - `state_id` - required int indicating one of a fixed set of workflow states. Is a foreign key (not enforced) to the lookup table `state`
 - `data` - optional text data holding the editable content. Originates from he TinyMCE editor.
 - `edit_user` - required int (foreign key lookup, not enforced) of user who made this particular `content_version`
 - `updated_date` - required datetime of saved date of this `content_version`

The create SQL is as follows:

```sql
USE [ccms]
GO
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[content_version](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[content_id] [int] NOT NULL,
	[version_id] [int] NOT NULL,
	[state_id] [int] NOT NULL,
	[data] [text] NULL,
	[edit_user] [int] NOT NULL,
	[updated_date] [datetime] NOT NULL
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO
```

## `layout` table
This table holds the relative paths to Layout template files, and a flag indicating whether that layout is active (this is to do). 

The `layout` table entries are abstracted to the controller `\ccms_asp\engine\classes\Content.asp` code. 

 - `id` - auto-increment primary key.
 - `layout_url` - required varchar relative URL of template file.
 - `active` - int indicating whether this template is available for use. This is not yet implemented.

The create SQL is as follows:

```sql
USE [ccms]
GO
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[layout](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[layout_url] [varchar](255) NOT NULL,
	[active] [int] NULL
) ON [PRIMARY]
GO
```

### Required `layout` data
The system setup requires that at least one row is added to this table, specifying a file holding the source HTML for a layout Template. This is because it is not possible to access any management or editing functions without a page template on which to render them.

Note that it is not currently possible to add templates via the admin manage Layouts although the UI option is there. See UI description (link TODO) for details.

I will eventually package this up with a couple of demo layout templates (_Home and Contentpage_).

## `page` table
The `page` table holds data that is abstracted in the controller code `\ccms_asp\engine\classes\Page.asp` class. A Page collects the data for a single web page.

 - `id` - auto-increment primary key.
 - `state` - required int, FK to `state` table. This flag is used for publication workflow, though the back-end functionality is not yet in place.
 - `name` - optional varchar, the name of this page instance. Possibly should be required.
 - `linktext` - required varchar, the linktext of this page instance , used when HTML links are generated.
 - `title` - optional varchar, the text rendered between HTML title tags of this page instance , used when a layout is applied to this page via `viewtree` references.
 - `description` - optional varchar, the text rendered in HTML meta description tags of this page instance , used when a layout is applied to this page via `viewtree` references.
 - `keywords` - optional varchar, the text rendered in HTML meta keywords tags of this page instance , used when a layout is applied to this page via `viewtree` references.
 - `created_date` - optional datetime, the created date of this page instance. This should probably be required.
 - `created_user` - required int, FK to `users` table, the created user of this page instance.
 - `updated_date` - optional datetime, the updated date of this page instance. This should probably be required.
 - `updated_user` - required int, FK to `users` table, the updating user of this page instance.
 - `layout_id` - optional int, FK to `layout` table. Probably redundant nowl; originally intended as the layout template applied to this page. See the `viewtree` section (link TODO).


The create SQL is as follows:

```sql
USE [ccms]
GO
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[page](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[state] [int] NOT NULL,
	[name] [varchar](255) NULL,
	[linktext] [varchar](255) NOT NULL,
	[title] [varchar](50) NULL,
	[description] [varchar](255) NULL,
	[keywords] [varchar](255) NULL,
	[created_date] [datetime] NULL,
	[created_user] [int] NOT NULL,
	[updated_date] [datetime] NULL,
	[updated_user] [int] NULL,
	[layout_id] [int] NULL
) ON [PRIMARY]
GO
```

### Required `page` data






