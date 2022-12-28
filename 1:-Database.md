# Database structure
The back end database consists of 10 tables describing the objects used in the system and the relationship between them. The tables describing the objects map directly to corresponding SSJS Classes in the `/ccms_asp/engine/classes/` namespace. 

Create a database called `ccms`, and create the following tables within it as described in the following sections:

 - Object tables
   - `users`: Holds user data. At least one entry needed up front
   - `content`: metadata for linked `content_version` list
   - `content_version`: an instance of content
   - `layout`: defines a layout template. At least one entry needed up front
   - `page`: defines a page. At least one entry needed up front
   - `viewtree`: holds a hierarchy of nodes, each abstracted to a `Node` object. At least one entry needed up front
 - Content mapping table
   - `page_content_ref`: links `content` with `page` as `n:1`
 - Lookup tables 
   - `content_types`: extendable groupings for content (news, article or whatever). At least one entry needed up front
   - `state`: static workflow states for `content_instance` objects
   - `session_data`: logged in session data for users


# Object tables

## `users` table
This table is required to be populated by at least one user because there are dependencies later on with other needed data that reference a user.

```sql
CREATE TABLE [users](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[login] [varchar](50) NOT NULL,
	[password] [varchar](50) NOT NULL,
	[fullname] [varchar](255) NOT NULL,
	[email] [nvarchar](50) NULL,
	[active] [bit] NOT NULL,
	[permissions] [int] NOT NULL
)
```
Note that The `permissions` field holds a bitmask, currently held only in the code. It may be useful to abstract this to a new table at some point.

Create an admin user with full rights:

```sql
insert into users 
    (login, password, fullname, email, active, permissions) 
values 
    ('admin', 'password', 'Administrator', 'admin@yourdomain.com',1 ,1)
```
Substituting your own password and optional email of course. The permission `1` is full admin rights.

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
CREATE TABLE [content](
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
)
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
CREATE TABLE [content_version](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[content_id] [int] NOT NULL,
	[version_id] [int] NOT NULL,
	[state_id] [int] NOT NULL,
	[data] [text] NULL,
	[edit_user] [int] NOT NULL,
	[updated_date] [datetime] NOT NULL
)
```

## `layout` table
This table holds the relative paths to Layout template files, and a flag indicating whether that layout is active (this is to do). 

The `layout` table entries are abstracted to the controller `\ccms_asp\engine\classes\Content.asp` code. 

 - `id` - auto-increment primary key.
 - `layout_url` - required varchar relative URL of template file.
 - `active` - int indicating whether this template is available for use. This is not yet implemented.

The create SQL is as follows:

```sql
CREATE TABLE [layout](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[layout_url] [varchar](255) NOT NULL,
	[active] [int] NULL
)
```

### Required `layout` data
The system setup requires that at least one row is added to this table, specifying a file holding the source HTML for a layout Template. This is because it is not possible to access any management or editing functions without a page template on which to render them.

Note that it is not currently possible to add templates via the admin manage Layouts although the UI option is there. See UI description (link TODO) for details.

I will eventually package this up with a couple of demo layout templates (_Home and Contentpage_).

For example:

```sql
insert into layout 
    (layout_url, active) 
values 
    ('template_name.tmpl',1)
```

where `template_name.tmpl` is a text file containing HTML markup and CCMS render tags, existing in the namespace `\ccms_asp\templates`. The underlying controller code expects any templates defined to exist as physical files in the above namespace.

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
 - `layout_id` - optional int, FK to `layout` table. Probably redundant now; originally intended as the layout template applied to this page, but see the `viewtree` section, as this supersedes this (link TODO).

The create SQL is as follows:

```sql
CREATE TABLE [page](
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
)
```

### Required `page` data
At least one entry is needed here up front, to allow a page to be displayed when first setting up the system:

```sql
insert into page 
    (state,name,linktext,title, created_user) 
values 
    (1,'home','Home','Homepage', 1)
```

Note that the user MUST EXIST in the users table!

# Relationship tables
The following two tables hold relationships that define the rendered pages and the site hierarchy; and indirectly, the navigation code output

## `viewtree` table
The `viewtree` table holds an abstracted hierarchical relationship between Page **references**. This means that the same page may be referenced multiple times within the viewtree. Each viewtree entry is programmatically abstracted as a `Node` object.

 - `id` - auto-increment primary key.
 - `page_id` - required int FK to `page` table.
 - `parent_id` - required int parent ID, referencing entry in this table by ID.
 - `layout_id` - optional int ID lookup to `template` table. The system code will walk up the tree to determine the layout for a given node, if this field is null/empty
 - `ordering` - optional int determining sibling order. This value is managed by the code.

The create SQL is as follows:
```sql
CREATE TABLE [viewtree](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[page_id] [int] NOT NULL,
	[parent_id] [int] NOT NULL,
	[layout_id] [int] NULL,
	[ordering] [int] NULL
)
```

The viewtree needs a default entry tying a Page to the root of the tree so a HTML page can be seen:

```sql
insert into viewtree (
    page_id, 
    parent_id, 
    layout)
values (
    1,    --FK page ID. See default for `page`, above
    0,    --root has no parent
    1     --FK `layout` id. See default for `layout`, above
)
```

## `page_content_ref` table
This table maps content IDs to page IDs when a Content object is created or added to a slot on a page being edited. The back-end code determines the physical location of the content by mapping the `slot_num` field value to the CCMS content tag with the same number (see CCMS Tags - REF TODO)

```sql
CREATE TABLE [page_content_ref](
	[content_id] [int] NOT NULL,
	[page_id] [int] NOT NULL,
	[slot_num] [int] NULL
)
```

# Lookup tables
Currently, there is one static lookup table, `state`, though the Permissions could well benefit from also being held in a table. There are also two extendable lookup tables - `session_data` and `content_types`. 

The existing `state` lookup table should be considered **read only**, and **must** be populated prior to the system being used. The values therein are used for workflow states of various object types, and will restrict the visibility of any editing controls and options within them depending on the permissions mask applied to the logged in user. 

It is planned that content objects flagged with a state other than ACTIVE on a logged into page, or indeed pages themselves, will only be visible to logged in users with appropriate permissions.

## `state` table

This table must be populated prior to use because `content_version` workflow states require the values found in this table.

 - `id` - required int, the ID of the state. should not be autoincrement
 - `name` - required varchar, the state name
 - `description` - optional varchar, description of state

```sql
CREATE TABLE [state](
	[id] [int] NOT NULL,    --does not need to be autoincrement!
	[name] [varchar](15) NOT NULL,
	[description] [varchar](255) NULL
) 
```

and the following 5 entries need to be inserted:

```sql
INSERT [state] ([id], [name], [description]) VALUES (1, 'active', 'Active, visible content')
INSERT [state] ([id], [name], [description]) VALUES (2, 'atwork', 'Content being edited')
INSERT [state] ([id], [name], [description]) VALUES (3, 'pending', 'Content awaiting approval')
INSERT [state] ([id], [name], [description]) VALUES (4, 'expired', 'Content that is no longer within date')
INSERT [state] ([id], [name], [description]) VALUES (5, 'rejected', 'Content failing approval')
```

## `content_types` table
The `content_types` table holds at least one content category. The types are currently used purely as a filter when selecting existing content objects.

 - `id` - PK, int, required autoincrement
 - `name` - required varchar, name of content type
 - `description` - optional varchar, description of content type

```sql
CREATE TABLE [content_types](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[name] [varchar](50) NOT NULL,
	[description] [varchar](255) NULL
)
```

We need at least one entry:

```sql
INSERT [content_types] (
    [name],
    [description]
)
values(
    'default',
    'default content type'
)
```

## `session_data` table
Finally, a table holding logged-in user session data is required. This table acts as a lookup table for a given session key, held as a cookie value against the current login session. [_Note there is work to do here to properly time out a session_]

 - `session_id` - required varchar, maps to user session GUID cookie
 - `user_id` - FK required user ID
 - `user_data` - required varchar JSON data of user properties
 - `active` - required int (0 or 1) is session active [_Note some work needed to time out better_]
 - session_opened - required datetime when session was first opened [_Note, some work neededto time out better_]

```sql
CREATE TABLE [session_data](
	[session_id] [varchar](50) NOT NULL,
	[user_id] [int] NOT NULL,
	[user_data] [varchar](255) NOT NULL,
	[active] [int] NOT NULL,
	[session_opened] [datetime] NOT NULL
)
```