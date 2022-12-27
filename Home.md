# CCMS (ASP version)

A (nearly) full-featured content management system I built more than 10 years ago, based on my consultancy experience with proprietary and open source CMS products. This version was originally built upon a Microsoft platform of Windows Server 2008, IIS 7 and SQL Server 2008. 

I began resurrecting this late in 2022 on a Windows 11 Pro machine with IIS 10 and SQL Server Express 15 and surprisingly, it was pretty straightforward to get running. Classic ASP is still built in to IIS, and enabling is simply a case of enabling the feature:

https://learn.microsoft.com/en-us/answers/questions/617264/classic-asp-on-windows-11-iis.html

Thankfully I had kept the SQL commands to rebuild the tables, and setting up a new database was simply a matter of deploying the (free) [SQL Server Management Studio](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16).

# Features
The original intention was to separate presentation from logical data structure, as many CMS products available at the time did not do this very well. Therefore, I put a lot of effort into separating the data from the presentation of that data. 

The system attempts to provide the following:

## Hierarchy separate from pages
Given a configured setup, the site hierarchy is built with **references** to Page objects, not the Page objects directly. This allows multiple references within the hierarchy to the same Page object.

## Interchangeable templates
The hierarchy (Viewtree object) allows for a Template to be assigned to any Node. The Template markup will be used for all descendent Nodes, unless overridden.

## Viewtree separate from pages
A Viewtree can be assembled from Nodes - that is, references to Page objects, thus allowing for the same Page to be present multiple times in different hierarchical locations.

## Built-in standard Navigation pattern code
In addition to the Navgigation API class which provides some simple methods to access various properties and structures of the current Viewtree, a number of functions are provided which use the Navigation API methods, to generate commonly used page navigation links, outputting as HTML lists:
 - top level section nav - i.e. main sections nav
 - left hand section navigation - shows descendants of current section
 - 'breadcrumb' navigation, showing path from 'self' to the homepage. 

## Classes representing the ORM (sort of)

## Built-in standard tag set

## Hook for custom presentation code 

### Ability to code custom presentation tags

## Content instancing and workflow

## User permissions


# Things to do
