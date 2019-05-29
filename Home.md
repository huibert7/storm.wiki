# Welcome to project Storm

I started working on project Storm in 2001. IBM had just acquired Informix Software and we needed a solution to migrate existing Informix Web Datablade customers to J2EE (preferably to IBM WebSphere).

Project Storm is an opinionated framework that clearly defines how components should be developed, used and documented, which simplifies adoption and increases productivity.

This document is divided into three different sections:

* Origins of Project Storm
* Using project Storm to migrate legacy Informix Web Datable and i.Sell web apps to J2EE
* Using project Storm to quickly build J2EE web applications

Most developers will probably want to jump directly to the last section

# Origins of Project Storm

Project Storm was developed after IBM acquired the database assets of Informix Software as a tool to help customers migrate their applications built with proprietary technologies to standard J2EE application servers such as IBM's WebSphere. In that process I developed a framework that enabled programmers with little or no J2EE experience to develop complex J2EE web applications.

Project Storm was burned from the experience my team and I built from writing web applications in the late nineties and early 2000's with the following tools:

* The Informix Web Datablade
* The Dynamo Application Server from Art and Technology Group (ATG)

## About the Informix Web Datablade
Illustra was a commercialized version of the Postgres object-relational database management system (DBMS) sold by Illustra Information Technologies, a company formed by Michael Stonebraker and Gary Morgenthaler. The technology's extensibility model centered on DataBlade modules that defined types and associated index methods, operators, and functions for purposes and data domains that included Web publishing, search and manipulation of text, and management of geospatial information. The company was sold to Informix in 1997. The technology was folded into the Informix 7 OnLine product line, leading eventually to the creation of the unified Informix Universal Server (IDS 9.2) product line. The entire Informix product line was sold to IBM in 2001.

When IDS 9.2 was released, Informix launched several datablades to demonstrate the potential of the new technology. Some of the most successful extensions available at launch were the web, excalibur text search and time series datablades.

The web datablade was a web development environment that allowed to easily create database powered web sites. Like many other contemporary solutions the dynamic HTML pages contained custom tags that allowed developers to easily display data stored in the IDS database. Unlike other web development platforms, though, web pages were stored and resolved inside the database, which simplified version control and application backup.

## Programming with the Informix Web Datablade
Although the web datable offered some advanced functions, most developers only used a limited number of custom tags in their web applications.

The original developer documentation for the Informix Web Datablade can be found here.

### Executing SQL queries in web pages
The main advantage of the web datable was that it made it very easy to develop database driven web applications.

**Example**
```<html>
<head>
   <title>Simple SQL query Demo</title>
</head>
<body>
   <?MISQL SQL="select first_name, last_name, title from staff;">
      <b>$1 $2</b>, $3<br>
   <?/MISQL>
</body>
</html>
```
This simple example produces the following HTML page:
```<html>
<head>
   <title>Simple SQL query Demo</title>
</head>
<body>
   <b>John Somebody</B>, Senior Consultant<br>
   <b>Joe Average</B>, Consultant<br>
   <b>Mark Markup</B>, Software Development Engineer<br>
</body>
</html>
```

The code is quite straightforward. The MISQL tag iterates over the result set, producing a line of HTML code for each row retrieved from the database. This is great for beginners who do not have to learn about more complex topics like jndi or connection pools. Anyone with basic SQL knowledge could start writing database backed applications in minutes.

### Using variables in web pages
You could create user-defined variables and assign default values to them by setting them using the NAME attribute of the MIVAR tag within an AppPage. The MIVAR tag was also used to display the value of a variable.

**Example**
```<html>
<head>
   <title>Simple Demo</title>
</head>
<body>
   <?MIVAR>$(SETVAR,$computer,Apple II)<?/MIVAR>
   <?MIVAR>My first computer was an: $computer<?/MIVAR>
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
```
<html>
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

```
<html>
<head>
   <title>Simple Upload Demo (Page 2)</title>
</head>
<body>
   <?MISQL SQL="insert into files values (0,filetoblob('$file','client','uploads','object'));">
   <?/MISQL>
</body>
</html>
```
### Conditional HTML blocks

Like any web development tool, the Informix Web Datablade made it easy to generate conditional web blocks, based on an expression value. For example, the following HTML block would be generated if the $computer variable was defined:

```
<?MIBLOCK COND="$(XST,$computer)">
   <?MIVAR>My first computer was an: $computer<?/MIVAR>
<?/MIBLOCK>
```

### Lessons learned from the success of the Informix Web Datablade
Simple tools may not produce cutting edge applications but allow for high productivity. At a time where many simple enterprise applications had to be quickly rewritten for the web, a simple tool that quickly enabled unexperienced developers to deliver results was exactly what the market required. Even today, the enduring success of scripting languages such as Ruby, Perl or PHP demonstrate that there is a need for simple tools. That said, ideally those simple tools should not sacrifice code readability or reusability on the altar of simplicity.

## About the Dynamo Application Server from Art and Technology Group (ATG)

Around 1999, Informix licensed the Dynamo Application Server from ATG to offer Informix customers e-commerce solutions. At the time, this application server was quite revolutionary because it allowed to generate dynamic web pages (.jhtml pages) when work on the JSP standard was still ongoing. In addition, .jhtml pages could use reusable custom tags written in Java called droplets. Droplets offered advanced functionality that is still not available in J2EE custom tags today, and did so at least two years before Sun introduced support for custom tags in J2EE 1.3.

Eventually ATG discovered that they had lost the application server battle and that they couldn't compete with BEA's WebLogic or IBM's WebSphere application servers. They migrated their e-commerce and personalization platform to J2EE (by using custom tags, although the droplet name remains) and were acquired by Oracle in late 2010.

As of today, Oracle still uses droplets in their ATG Web Commerce platform which is used by major retailers around the world.

The following code snippet (extracted from the Oracle ATG documentation site) shows how a droplet is used to implement a switch tag, which is the functional equivalent to the <?MIBLOCK> tag used by the Web Datablade.

```
<dsp:importbean bean="/atg/dynamo/droplet/Switch"/>

<tr>
  <td valign=top><dsp:valueof param="person.name"/></td>
  <td valign=top><dsp:valueof param="person.skillLevel"/></td>
  <td valign=top>
    <dsp:droplet name="Switch">
      <dsp:param name="value" param="person.hasCar"/>
      <dsp:oparam name="false">
        none
      </dsp:oparam>
      <dsp:oparam name="true">
        can carry <dsp:valueof param="person.carCapacity"/>
        <dsp:droplet name="Switch">
          <dsp:param name="value" param="carCapacity"/>
          <dsp:oparam name="1"> person</dsp:oparam>
          <dsp:oparam name="default"> people</dsp:oparam>
        </dsp:droplet>
      </dsp:oparam>
    </dsp:droplet>
  </td>
</tr>
```
It has been argued that this kind of programming forces UX developers to learn a new language since this is no longer standard HTML. That is true, but the fact is that, as long as all tags are properly documented, this "new" language is extremely easy to learn and I have seen no adoption problems at all. On the contrary, UX developers understand the idea very quickly and start creating new pages using droplets in a snap.

### Lessons learned from using ATG droplets
There are big benefits to be obtained from standard reusable web components. For example, development can be clearly divided between UX developers who focus on the presentation and back-end developers who deliver the reusable components. From a code quality point of view, custom tags can be easily unit-tested and code reuse improves robustness.

# Using project Storm to migrate legacy Informix Web Datable and i.Sell (or ATG) web apps to J2EE

Between 1997 and 2001 my team and I developed a large number of applications for our customers, including Instant Intranet (a web based CMS) and Instant Portal (a collection of reusable components for enterprise use such as online surveys, reporting tool, etc.). After IBM purchased Informix, ATG became a competitor and the future of the Web Datablade became unclear, which made me think about possible options to migrate the applications we had created to J2EE. That is why we started to work on the Project Storm.

At the time I had already decided that encapsulating SQL queries in custom tags was the way to go. JSP pages should definitively never include any SQL queries. Therefore, Project Storm had to provide the following functionality in order to help migrate legacy Web Datablade and ATG web apps:

* General tags that mimic the functionality provided by standard Informix and ATG tags
* Automatically handle incoming uploaded files
* A framework that allows Java developers to easily create new custom tags that can be easily documented and used

During the years 2001-2005, Project storm was heavily used to migrate web applications of different levels of complexity, demonstrating that it is a mature and solid tool for J2EE development.

# Using project Storm to quickly build J2EE web applications

## Guiding principles

Project Storm was built on the following principles
* Dynamic web application development doesn't have to be hard
* JSP pages should contain as little Java code as possible to improve readability
* Business logic should be contained in reusable components
* Business objects should be standardized
* Documentation should be easy to write and easy to consume

## Dynamic web application development doesn't have to be hard
Not all applications are alike. Some are very simple and will be used only by hundreds or thousands of users. In many cases they replace client/server applications that became obsolete. These applications often need to be built by in-house developers with little to no budget and do not have scalability levels that require using extremely complex technologies. Project Storm is great for this kind of projects and scales extremely well.

**Configuration**

You first need to update your web.xml file. Add the following xml lines to your <web-app> to register the storm tag library:

```
<taglib>
   <taglib-uri>stormtags</taglib-uri>
   <taglib-location>/WEB-INF/taglib.tld</taglib-location>
</taglib>
 ```

Also add the following lines to register the FileUploadFilter that will handle file uploads automatically

```
<filter>
   <filter-name>FileUploadFilter</filter-name>
   <display-name>FileUploadFilter</display-name>
   <filter-class>com.ibm.instantportal.tags.general.utilities.filter.FileUploadFilter</filter-class>
   <init-param>
      <param-name>tempDirectory</param-name>
      <param-value>C:\storm\temp\</param-value>
   </init-param>
</filter>
<filter-mapping>
   <filter-name>FileUploadFilter</filter-name>
   <url-pattern>/*</url-pattern>
</filter-mapping>
```
Please feel free to change the path of the directory where the uploaded files will be stored temporarily. Just make sure that it is a location your web application can read from.

The file taglib.tld contains the definition of each one of the standard project storm tags and must be placed in the WEB-INF directory of your java web app on your application server (I usually work with WebSphere Liberty Profile).

**Start developing**

This is all the code that you need to add at the beginning of your JSP page in order to use the project storm tags:

```
<%@ page language="java" contentType="text/html; charset=ISO-8859-1" pageEncoding="ISO-8859-1"%>
<%@ taglib prefix="st" uri="WEB-INF/taglib.tld"%>
```

## JSP pages should contain as little Java code as possible to improve readability
UX developers should be able to build their web pages armed only with a good knowledge of HTML, CSS and JavaScript. By providing them with custom tags that are very similar to standard HTML, they do not need to learn any Java.

## Business logic should be contained in reusable components
This was the idea behind EJBs. However, EJBs failed because they were too complex. On the other hand, custom tags can be developed by Java programmers who only require basic Java and SQL proficiency. They just need to subclass one the basic tags and they are ready to go. Is it better if the custom tag developer is a Java expert? Yes it is, but it is not required. Java beginners can start writing custom tags in a couple of hours.

In general it is recommended that you use two separate taglibs. The first one is project storm's (with the prefix  "st"). The second one will contain the tags you create by subclassing either the StormSuccessTag or StormLoopTag classes. Advanced users may also want to subclass StormTag, although this shouldn't be necessary in most cases. More on this later.

```
<%@ page language="java" contentType="text/html; charset=ISO-8859-1" pageEncoding="ISO-8859-1"%>
<%@ taglib prefix="st" uri="WEB-INF/taglib.tld"%>
<%@ taglib prefix="mt" uri="WEB-INF/mytaglib.tld"%>
```


## Business objects should be standardized
JSP tags should return standardized business objects as POJOs (Plain Old Java Beans). That means that (when possible) when a tag either receives or returns a business object such as Customer, Account or Product, it needs to have a clearly defined structure. Therefore, a developer using the FindCustomer, UpdateCustomer or InsertCustomer know exactly what parameter type needs to be supplied. It will always be a Customer java bean.

## Documentation should be easy to write and easy to consume
Most developers hate coding standards unless they get to chose them. That said, it is hard to argue that coding standards do no help improve code readability and code overall code quality. Project Storm also tries to make new developers more productive, quicker by providing a simple way to document the reusable code (in this case, the custom tags). By ensuring that all custom tags behave in a similar way and use a common set of inner tags, learning to use new tags is extremely easy. In most cases, new front-end developers will feel comfortable using existing Project Storm's custom tags in a matter of hours. Back-end developers can start producing new custom tags in a day.

# Project Storm custom tags
Project Storm provides the following custom tags which are useful for flow control operations, formatting, and to determine the value of parameters.

* Evaluate
* For
* FormatNumber
* IsDefined
* IsNull
* Switch

## Evaluate
The <st:Evaluate> tag evaluates expressions using RPN (Reverse Polish Notation) also known as postfix notation. This notation allows mathematical expressions to be specified without parentheses by placing the operators after the operands. The result of the evaluation is stored in a variable called result. The following example illustrates the use of this tag:

```
<st:Evaluate formula=”9 param:Template <” format=”#”>
   <st:Success name=”dummy” type=”java.lang.String”>
     Result: <%=result%>
   </st:Success>
</st:Evaluate>
```
In this example, the expression compares 9 with param:Template (a parameter received
by the JSP page) using a less than operator, <. If 9 is less than param:Template, that is the comparison yields a true value, the result will be 1, otherwise 0. The format parameter determines a special output for the result, where the number sign (#) specifies a single digit. All the typical operators are available, such as: + - * / < > <= >= !=.

<table>
   <tr>
      <td colspan="2"><b>Evaluate</b></td>
   </tr>
   <tr>
      <td><b>Parameters</b></td>
      <th>Required</th>
      <th>Type</th>
      <th>Range</th>
      <th>Expression</th>
   </tr>
   <tr>
      <td>formula</td>
      <th>*</th>
      <th><samp>String</samp></th>
      <td></td>
      <th><samp>yes</samp></th>
   </tr>
   <tr>
      <td>format</td>
      <th></th>
      <th><samp>String</samp></th>
      <td></td>
      <th><samp>yes</samp></th>
   </tr>
   <tr>
      <td><b>Inner tags</b</td>
      <th>Required</th>
      <th>Name</th>
      <th colspan="2">Type</th>
   </tr>
   <tr>
      <td>Success</td>
      <td></td>
      <th><samp>result</i></samp></th>
      <th colspan="2"><samp>java.lang.String</samp></th>
   </tr>
</table>

## For
<st:For> is a tag used to create cycles, with a similar syntax to Java's for statement. For example:

```
<st:For indexAttribute=”index” initialValue=”0” finalValue=”<%=(new
Integer((new Integer(request.getParameter(\”num_options\”))).
intValue()-1)).toString()%>” step=”1”>
  <st:Loop name=”index” type=”java.lang.Integer”>
     <textarea name=”option<%=index%>” cols=”20” rows=”2”>
     Option <%=index%>
     </textarea>
   </st:Loop>
</st:For>
```
In this example the for loop will iterate from the initialValue to the finalValue. the value of the index variable is increased or decreased depending on the step parameter. The step parameter specifies how to change the index value after each iteration. In this example, if the parameter num_options takes the value 3, the output for this example is:
```
<textarea name=”option0” cols=”20” rows=”2”>Option 0</textarea>
<textarea name=”option1” cols=”20” rows=”2”>Option 1</textarea>
<textarea name=”option2” cols=”20” rows=”2”>Option 2</textarea>
```

<table>
   <tr>
      <td colspan="2"><b>For</b></td>
   </tr>
   <tr>
      <td><b>Parameters</b></td>
      <th>Required</th>
      <th>Type</th>
      <th>Range</th>
      <th>Expression</th>
   </tr>
   <tr>
      <td>indexAttribute</td>
      <th>*</th>
      <th><samp>String</samp></th>
      <td></td>
      <th><samp>yes</samp></th>
   </tr>
   <tr>
      <td>initialValue</td>
      <th>*</th>
      <th><samp>String</samp></th>
      <td></td>
      <th><samp>yes</samp></th>
   </tr>
   <tr>
      <td>finalValue</td>
      <th></th>
      <th><samp>String</samp></th>
      <td></td>
      <th><samp>yes</samp></th>
   </tr>
   <tr>
      <td>step</td>
      <th></th>
      <th><samp>String</samp></th>
      <td></td>
      <th><samp>yes</samp></th>
   </tr>
   <tr>
      <td><b>Inner tags</b</td>
      <th>Required</th>
      <th>Name</th>
      <th colspan="2">Type</th>
   </tr>
   <tr>
      <td>Loop</td>
      <td></td>
      <th><samp><i>indexAttribute</i></samp></th>
      <th colspan="2"><samp>java.lang.Integer</samp></th>
   </tr>
</table>

## FormatNumber
The <st:FormatNumber> tag is used to give a special format to numbers.

**Example**
```
<st:FormatNumber number=”<%=(new Double(DSCResult.
getProduct().getDiscountedPrice())).toString()%>” decimals=”2”
decimalsSeparator="." thousandsSeparator=",">
   <st:Success name=”formattedNumber” type=”java.lang.String”>
     <td><font size=”-1”><%=formattedNumber%></td>
   </st:Success>
</st:FormatNumber>
```
In this example, the price will be displayed with two decimal places, using a dot as the separator. When the thousandsSeparator parameter is present, the number will be formatted using a comma for every three decimal positions.

<table>
   <tr>
      <td colspan="2"><b>FormatNumber</b></td>
   </tr>
   <tr>
      <td><b>Parameters</b></td>
      <th>Required</th>
      <th>Type</th>
      <th>Range</th>
      <th>Expression</th>
   </tr>
   <tr>
      <td>number</td>
      <th>*</th>
      <th><samp>String</samp></th>
      <td></td>
      <th><samp>yes</samp></th>
   </tr>
   <tr>
      <td>decimals</td>
      <th>*</th>
      <th><samp>Integer</samp></th>
      <td></td>
      <th><samp>yes</samp></th>
   </tr>
   <tr>
      <td>decimalsSeparator</td>
      <th></th>
      <th><samp>String</samp></th>
      <td></td>
      <th><samp>yes</samp></th>
   </tr>
   <tr>
      <td>thousandsSeparator</td>
      <th></th>
      <th><samp>String</samp></th>
      <td></td>
      <th><samp>yes</samp></th>
   </tr>
   <tr>
      <td><b>Inner tags</b</td>
      <th>Required</th>
      <th>Name</th>
      <th colspan="2">Type</th>
   </tr>
   <tr>
      <td>Success</td>
      <td></td>
      <th><samp>result</samp></th>
      <th colspan="2"><samp>java.lang.String</samp></th>
   </tr>
</table>

## IsDefined and IsNull
The Storm project provides two custom tags to deal with parameter values before using them.
<st:IsDefined> returns true when the parameter specified in paramName exists. A parameter exists when it has been defined previously in the application. If the parameter is unknown,
the tag returns false. This tag is very useful to avoid using a parameter that doesn't exist yet.

**Example**
```
<st:IsDefined paramName=”Action”>
   <st:Case value=”true”>
     <st:Switch value=”<%=request.getParameter(\”Action\”)%>”>
        <st:Case value=”Approve”>
           <!-- Do something -->
        </st:Case>
     </st:Switch>
   </st:Case>
</st:IsDefined>
```
<st:IsNull> returns true when the parameter specified through the value argument is null. This tag allows developers to avoid NullPointerExceptions from being thrown when a parameter contains the value null.

**Example**
```
<st:IsNull value=”<%=request.getParameter(\”Filename\”)%>”>
  <st:Case value=”false”>
     <!-- Do something -->
  </st:Case>
</st:IsNull>
```

<table>
   <tr>
      <td colspan="2"><b>IsDefined</b></td>
   </tr>
   <tr>
      <td><b>Parameters</b></td>
      <th>Required</th>
      <th>Type</th>
      <th>Range</th>
      <th>Expression</th>
   </tr>
   <tr>
      <td>paramName</td>
      <th>*</th>
      <th><samp>String</samp></th>
      <td></td>
      <th><samp>yes</samp></th>
   </tr>
   <tr>
      <td><b>Inner tags</b</td>
      <th>Required</th>
      <th>Name</th>
      <th colspan="2">Type</th>
   </tr>
   <tr>
      <td>Case</td>
      <td></td>
      <th><samp>n/a</samp></th>
      <th colspan="2"><samp>n/a</samp></th>
   </tr>
</table>

<table>
   <tr>
      <td colspan="2"><b>IsNull</b></td>
   </tr>
   <tr>
      <td><b>Parameters</b></td>
      <th>Required</th>
      <th>Type</th>
      <th>Range</th>
      <th>Expression</th>
   </tr>
   <tr>
      <td>value</td>
      <th>*</th>
      <th><samp>String</samp></th>
      <td></td>
      <th><samp>yes</samp></th>
   </tr>
   <tr>
      <td><b>Inner tags</b</td>
      <th>Required</th>
      <th>Name</th>
      <th colspan="2">Type</th>
   </tr>
   <tr>
      <td>Case</td>
      <td></td>
      <th><samp>n/a</samp></th>
      <th colspan="2"><samp>n/a</samp></th>
   </tr>
</table>

## Switch
The switch tag provides a useful substitute for switch statements written in Java. The following example illustrates the use of this tag.
```
<st:Switch value=”<%=request.getParameter(\”ChartType\”)%>”>
   <st:Case value=”LineChart”>
     <option value=”VerticalBarChart”>Vertical Bars
     <option value=”HorizontalBarChart”>Horizontal Bars
     <option value=”LineChart” selected>Lines
   </st:Case>
   <st:Case value=”HorizontalBarChart”>
     <option value=”VerticalBarChart”>Vertical Bars
     <option value=”HorizontalBarChart” selected>Horizontal Bars
     <option value=”LineChart”>Lines
   </st:Case>
   <st:Default>
     <option value=”VerticalBarChart”>Vertical Bars
     <option value=”HorizontalBarChart”>Horizontal Bars
     <option value=”LineChart”>Lines
   </st:Default>
</st:Switch>
```
The <st:Default> tag is optional. When it is used, it should be the last one to be included, after all <st:Case> tags. Its contents will be displayed only when no other case is matched.

<table>
   <tr>
      <td colspan="2"><b>Switch</b></td>
   </tr>
   <tr>
      <td><b>Parameters</b></td>
      <th>Required</th>
      <th>Type</th>
      <th>Range</th>
      <th>Expression</th>
   </tr>
   <tr>
      <td>value</td>
      <th>*</th>
      <th><samp>String</samp></th>
      <td></td>
      <th><samp>yes</samp></th>
   </tr>
   <tr>
      <td><b>Inner tags</b</td>
      <th>Required</th>
      <th>Name</th>
      <th colspan="2">Type</th>
   </tr>
   <tr>
      <td>Case</td>
      <td></td>
      <th><samp>n/a</samp></th>
      <th colspan="2"><samp>n/a</samp></th>
   </tr>
   <tr>
      <td>Default</td>
      <td></td>
      <th><samp>n/a</samp></th>
      <th colspan="2"><samp>n/a</samp></th>
   </tr>
   <tr>
      <td>Error</td>
      <td></td>
      <th><samp>n/a</samp></th>
      <th colspan="2"><samp>n/a</samp></th>
   </tr>
</table>