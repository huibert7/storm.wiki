# Welcome to project Storm

I started working on project Storm in 2001. IBM had just acquired Informix Software and we needed a solution to migrate existing Informix Web Datablade customers to J2EE (preferably to IBM WebSphere).

## About the Informix Web Datablade
Illustra was a commercialized version of the Postgres object-relational database management system (DBMS) sold by Illustra Information Technologies, a company formed by Michael Stonebraker and Gary Morgenthaler. The technology's extensibility model centered on DataBlade modules that defined types and associated index methods, operators, and functions for purposes and data domains that included Web publishing, search and manipulation of text, and management of geospatial information. The company was sold to Informix in 1997. The technology was folded into the Informix 7 OnLine product line, leading eventually to the creation of the unified Informix Universal Server (IDS 9.2) product line. The entire Informix product line was sold to IBM in 2001.

When IDS 9.2 was released, Informix launched several datablades to demonstrate the potential of the new technology. Some of the most successful extensions available at launch were the web, excalibur text search and time series datablades.

The web datablade was a web development environment that allowed to easily create database powered web sites. Like many other contemporary solutions the dynamic HTML pages contained custom tags that allowed developers to easily display data stored in the IDS database. Unlike other web development platforms, though, web pages were stored and resolved inside the database, which simplified version control and application backup.

## Programming with the Informix Web Datablade
Although the web datable offered some advanced functions, most developers only used a limited number of custom tags in their web applications.

The original developer documentation for the Informix Web Datablade can be found here.

### Using variables in web pages
You could create user-defined variables and assign default values to them by setting them using the NAME attribute of the MIVAR tag within an AppPage. The MIVAR tag was also used to display the value of a variable.

**Example**
```<html>
<head>
   <title>Simple Demo</title>`
</head>`
<body>`
   <?MIVAR>$(SETVAR,$computer,Apple II)<?/MIVAR>`
   <?MIVAR>My first computer was an: $computer<?/MIVAR>`
</body>
</html>
```

This simple page would be translated by the Web Datablade to:

```
<html>
<head>
   <title>Simple Demo</title>
</head>
<body>
   My first computer was an: Apple II
</body>
</html>
```

The nice thing about the Web datable is that it would automatically parse the header and create variables for all GET and POST parameters, including multipart/form-data used to handle file uploads. Uploaded files would be stored in a temp directory and erased automatically after the page was executed. In this case, the variable would contain the path to the uploaded file. This allowed files to be easily upload to the database in smart blob fields.

**Example (Uploading a file to a blob)**
```<html>
<head>
   <title>Simple Upload Demo (Page 1)</title>
</head>
<body>
   <form name="myForm" method="post" enctype="multipart/form-data" action="http://localhost/page2">
      <input type="file" name="theFile">
      <p>
      <button type="submit">Submit</button>
   </form>
</body>
</html>
```

The second page uploads the file to the database.

```<html>
<head>
   <title>Simple Upload Demo (Page 2)</title>
</head>
<body>
</body>
</html>
```
### Using Web Datablade Tags in web pages