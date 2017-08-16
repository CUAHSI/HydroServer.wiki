## Hydroserver for PHP ~ Project development Milestones !!

Hydroserver Lite is a lightweight multi-platform version of Hydroserver that can run on Linux servers and on shared webhosting sites.

_Tiffani, rohitkh, rburch, jirikadlec2 {5/22/2012 – 7/18/2012}_  

See also: [Coding Rules](Coding-Rules)  

**Objectives**  

Develop a PHP web application with the following functions:  
1) Adding, and uploading hydrological observation data to a MySQL ODM database from different locations using a web form interface.  
2) Viewing the locations and data values using map, table and graph.

3) Editing existing hydrological observation data in the MySQL ODM database using a web form interface.

4) Managing users - administrator, teacher, student  
5) Web service API (application programming interface) for reading and writing data values on the server by HydroDesktop and iPad.

**Milestones for version 1 - June 18, 2012**

Home Page (his/client) **<span style="color:#008000">done</span>**

Navigation in sidebar**<span style="color:#008000">done</span>****<span style="color:#008000">  
</span>**

User Management **<span style="color:#008000">done</span>**

Add a new user **<span style="color:#008000">done</span>**

Change user's password **<span style="color:#008000">done</span>**

Change user's authority **<span style="color:#008000">done</span>**

Remove existing user **<span style="color:#008000">done</span>**

Database Management

Add a new Site**<span style="color:#008000">done</span>**

Add Data values

Add a single value **<span style="color:#008000">done</span>**

Add multiple values**<span style="color:#008000">done</span>**

View Data (accessible to public)

View sites in map **<span style="color:#008000">done</span>**

Search by geographic location **<span style="color:#008000">done</span>**

View site details**<span style="color:#008000">done</span>**

View data plot (graph) - single variable and method **<span style="color:#008000">done</span>**

View data table **<span style="color:#008000">done</span>**

Export data to CSV file **<span style="color:#008000">done</span>**

<span style="color:#000000">WaterOneFlow web services for HydroDesktop, HIS Central and HydroExcel</span> **<span style="color:#008000">done</span>**

<span style="color:#000000">Detailed testing on the MOSS site</span>** <span style="color:#008000"></span> ****<span style="color:#008000">done</span>**

**Milestones for version 2 - July 18, 2012**

Help Center (/his/client/help.php)

Link to Issue tracker on hydroserverlite.codeplex.com, Link to software download page (for deployment) **<span style="color:#008000">done</span>**

Add explanation how to post an issue **<span style="color:#008000">done</span>**

Integrate with the Wordpress blog

Integrate with login on the blog. User with blog login is logged in on the data explorer **<span style="color:#ff0000">not required, separate project</span>**

Database Management

Manage default settings

(vertical datum, time zone, spatial reference, site comments) **<span style="color:#008000">done</span>**

Add a new Method - **<span style="color:#008000">done</span>**

Manage types for a method **<span style="color:#008000">done</span>**

Add a new type (variable) **<span style="color:#008000">done</span>**

Edit existing method **<span style="color:#008000">done</span>**

Edit existing type **<span style="color:#008000">done</span>**

Add a site - upload picture **<span style="color:#008000">done</span>**

Edit an existing site **<span style="color:#008000">done</span>**

change site comments, change site picture **<span style="color:#008000">done</span>**

Add Data values **<span style="color:#008000">done</span>**

Upload values from a CSV file **<span style="color:#008000">done</span>**

Documentation on creating the CSV file **<span style="color:#008000">done</span>**

Edit data values (access from view - site details - table) **<span style="color:#008000">done</span>**

View Data (accessible to public)

View site details - show picture<span style="color:#ff0000"> <span style="color:#000000">of site</span></span>**<span style="color:#ff0000"></span>**  
**<span style="color:#008000">done</span>**

View data plot (graph) - show two variables **<span style="color:#ff0000">not done, out of scope or HydroServerLite specification  
</span>**

Deployment

Create deployment and installation instructions - on the codeplex site **<span style="color:#008000">done</span>**

Move configuration settings to a single configuration file **<span style="color:#008000">done</span>**

Create script for populating an empty database with tables **<span style="color:#008000">done</span>**

Test on multiple webhosting sites (Godaddy, free web hosting, hostgator) **<span style="color:#008000">done</span>**

Integration with CUAHSI HIS

Page for registering at HIS Central - Add Documentation on help page **<span style="color:#008000">done (hydroserverlite.codeplex.com/documentation)  
</span>**

Page for updating HIS Central - Add Documentation on help page  
**<span style="color:#008000">(hydroserverlite.codeplex.com/documentation)</span>**

Internationalization

      Support for international place names and UTF-8 character set **<span style="color:#008000">done</span>**

Advanced Testing

Fix warnings and notices in code **<span style="color:#ff0000">some warnings still exist</span>**  

  Connecting with HydroDesktop and HIS Central **<span style="color:#008000">done</span>**

Add Link on the help page  
Web services API for data editing from HydroPad **<span style="color:#ff0000">work in progress, additional testing needed</span>**

</div>