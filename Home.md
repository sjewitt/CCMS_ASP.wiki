# CCMS (ASP version)

A (nearly) full-featured content management system I built more than 10 years ago, based on my consultancy experience with proprietary and open source CMS products. This version was originally built upon a Microsoft platform of Windows Server 2008, IIS 7 and SQL Server 2008. I used server-side JavaScript rather than VBScript because VB is- well - ugh... Well, actually I was not particularly familiar with VB, so decided to use SSJS, though the amount of documentation for SSJS and ASP is quite limited compared to VB/VB.NET.

I began resurrecting this old code late in 2022 on a Windows 11 Pro machine with IIS 10 and SQL Server Express 15 and surprisingly, it was pretty straightforward to get running. Classic ASP is still built in to IIS, and enabling is simply a case of enabling the feature:

https://learn.microsoft.com/en-us/answers/questions/617264/classic-asp-on-windows-11-iis.html

Thankfully I had kept the SQL commands to rebuild the tables, and setting up a new database was simply a matter of deploying the (free) [SQL Server Management Studio](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16).

# Features
The original intention was to separate presentation from logical data structure, as many CMS products available at the time did not do this very well. Therefore, I put a lot of effort into separating the data from the presentation of that data. 

The system attempts to provide the following - though some is in need of revisiting and extending:

## Hierarchy separate from pages
Given a configured setup, the site hierarchy is built with **references** to Page objects, not the Page objects directly. This allows multiple references within the hierarchy to the same Page object.

## Interchangeable templates
The hierarchy (Viewtree object) allows for a Template to be assigned to any Node. The Template markup will be used for all descendent Nodes, unless overridden.

## Viewtree separate from pages
A Viewtree can be assembled from Nodes - that is, references to Page objects, thus allowing for the same Page to be present multiple times in different hierarchical locations.

## Built-in standard Navigation patterns code
In addition to the Navgigation API class which provides some simple methods to access various properties and structures of the current Viewtree, a number of functions are provided which use the Navigation API methods, to generate commonly used page navigation links, outputting as HTML lists:
 - top level section nav - i.e. main sections nav
 - left hand section navigation - shows descendants of current section
 - 'breadcrumb' navigation, showing path from 'self' to the homepage. 

## Classes representing the ORM (sort of)
The API code tries to represent the underlying database table structure, and provides methods that should be applied, ultimately, to the underlying data.

## Built-in standard tag set
A number of Template tags are recognised by the provided rendering and editing code and can be used in any custom Template. May of these will trigger permission-based editing options on login.

## Hook for custom presentation code
There is a rendering hook in the provided code that allows for arbitrary custom code execution, including...

### Ability to code custom presentation tags
As long as custom code is available, any arbitrary Template tags may be added to embed custom rendering points.

## Content instancing and workflow
Text Content objects are further abstracted as ContentInstance objects, representing a history and state management queue. Currently, each save within the TinyMCE text editor plugin creates a new at-work instance

## User permissions
A rudimentary user permission logic is in place, allowing for different levels of access to the underlying management of the objects within the system.

# Editor features
I integrated [TinyMCE editor](https://www.tiny.cloud/) for content editing. It is set up to use images uploaded to the `/images/` subdirectory and it is integrated with the Viewtree to present link targets of each Node in the Viewtree, as well as to certain binaries (PDFs etc.).
It is currently a very old version... 

## Image upload
I added an image upload capability, actually via a modification of an old image upload script I found somewhere - I'll try and find the reference. The uploaded image is dropped in the `/images/` subdirectory and are automatically then available via the TinyMCE editor.

## Binary upload and usage
Similarly, downloadable items (pdf etc.) can be uploaded, and these also become available in the TinyMCE editor automatically.

## User permissions
I created a management interface to add Users to the database and apply permissions to the users, allowing access - or not - to different bits of functionality with the editing environment

# Things to do
There are a number of fixes and tidy-ups needed, and details can be seen in this repo's Issues.
