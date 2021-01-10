~~~
Course              : CSE 4500 Platform Computing
Quarter             : Spring 2021
Prerequisites       : CSE 2020
Instructor          : "David Turner" <dturner@csusb.edu>
Office hours        : Send me an email if you have personal questions.
~~~

## Learning Objectives

* Develop mobile, cloud-based or web-based app design and development skills.
* Learn about cross and multi-platform issues and virtual reality and social network concepts.

<!--
## Discord

I will regularly make myself available on Discord to answer questions.
-->
<!-- [Click here to join the Discord server.](https://discord.gg/RntNse4) -->

## Core Assignments

The following assignments can be completed by searching for relevant documentation, tutorials and articles.

1) _Git._  Create a remote git repository on [GitHub](https://github.com/) and use this for remainder of the course.  Maintain all code you write throughout this course in your remote repository. Each time you send me an email, I will look at your repository to see the state of your work. So that I can access your repository without searching for it, include a link to your remote repository _in all emails you send to me._ If you set your repository to be private, then add me as a collaborator (my GitHub id is _csusbdt_).
1) _JSON._ Create a simple Node.js program or Web page script element that illustrates the use of the predefined javascript functions `JSON.parse` and `JSON.stringify`.  If you decide to use Node.js, then put the code in a file named `json_test.js`. If you decide to use a Web page, then put the code in a file named `json_test.html`.
1) _API._ Create a simple Node.js program or Web page script element that retrieves information in JSON format from a public API.  For example, the [Sunset and sunrise times API](https://sunrise-sunset.org/api), but there are many others.  Use JSON.parse to convert the retrieved JSON string into a javascript object and then use this object to display some of the retrieved data.  You can solve the problem in one of the following 2 ways.
   * Write a node.js program.  Call the file `api_test.js`.  Use `node-fetch` or something from the http or https modules to get data from the Web API and then use `console.log` to display the data in the terminal window.  You don't need to implement a nodejs server to display the data through a browser (although that would be a good exercise).
   * Create an HTML file with a script element.  Call the file `api_test.html`. In the script element, use either `fetch`, `XMLHttpRequest` or a library to retrieve JSON data over the internet.  Display the retrieved data in the Web page using `document.getElementById`, `innerHTML` or some other approach.

| Assignment                | Points |
|---------------------------|:------:|
| Git                       | 12     |
| JSON                      | 12     |
| API                       | 12     |

## Project Assignment

You have the option of completing the Firebase Project Assignment (defined below)
or defining your own alternative research and development project (defined by you).
Here are some examples of alternative projects:

* A video game that makes use of the internet in some way, such as game saves, downloadable content, social media integration, multiplayer, etc.  It can be a game implemented as a Web app, a mobile app or as a desktop app built with a game engine such as Unity, Unreal Engine, GameMaker, etc.
* A single-player video game that does not make use of the internet.
* A Web app or mobile app to support a business.
* Research and experimentation to help with a Web app or mobile app you are responsible for at work.
* Research and experimentation with technologies you find interesting, such as virtual reality, React, Node.js, Laravel, Heroku, Facebook, etc.
* A multi-platform demonstration that lets users interact with application state from a web browser and from an Android or iOS app.
* Experimentation with internet-connected devices other than phones and computers.
* Something else that you want to do.

If you want to define your own project, you should email me a description of what you propose to do.
If I accept your proposal, you're good to go.  However, you must still maintain source code in a repository that I can access,
and you must submit progress reports that reference changes to the files and folders in your repository that demonstrate continuous progress.

_How do I define my own project?_

In the following section I describe a Firebase project.  Use my description as a template to define your own project and include your project description in every progress report email you send to me.

## Firebase Project Assignment

1) _Firebase App._  Create a Firebase project and within this project, add one or more of the following: iOS app, Android app, Web app, Unity app.
1) _Firebase Authentication._ Extend your Firebase app(s) so that it uses Firebase authentication.
1) _Cloud Firestore._ Extend your Firebase app(s) to use Cloud Firestore in some way.
1) _App._ Continue to extend and improve your app(s) throughout the remainder of the semester.

## Progress Reports

There are 8 progress reports that you need to submit for this course.

_Submission Instructions_

* Submissions are done by email to dturner@csusb.edu.
* Do not send attachments.  Keep it brief and write it up directly in the email.
* Include your project description in every progress report email you send to me.
* Briefly describe what you did since your last progress report.
* Include a link to your source code repository in __every__ email.
* If your work is a running system that I can access in a web browser, include a link to it.
* If your running system has a login function, include a username and password that I can use to login.
* Progress report deadlines and point values are as follows.

_Deadlines_

| Email              |  Deadline  | Points |
|--------------------|------------|:------:|
| Progress Report 1  |   Feb 4    |   8    |
| Progress Report 2  |   Feb 18   |   8    |
| Progress Report 3  |   Mar 4    |   8    |
| Progress Report 4  |   Mar 18   |   8    |
| Progress Report 5  |   Apr 1    |   8    |
| Progress Report 6  |   Apr 15   |   8    |
| Progress Report 7  |   Apr 29   |   8    |
| Progress Report 8  |   May 13   |   8    |

_Important_

Reported progress must be evidenced by changes to your repository. If there are no meaningful changes that demonstrate progress, then you receive zero points for the progress report.  To demonstrate progress, you would normally push source code experiments into your remote repository but you may also report progress by pushing your research notes.

Your code does not need to run.  Push your work regularly into your remote repository in whatever state it is in.

## Course Grade Calculation

There is a total of 100 possible points.
I will compute your final course grade by adding all points you earned
and then use the following scale to assign a letter grade. 

| Points   | Grade |
|----------|:-----:|
| 94 - 100 |   A   |
| 90 - 93  |   A-  |
| 87 - 89  |   B+  |
| 83 - 86  |   B   |
| 80 - 82  |   B-  |
| 77 - 79  |   C+  |
| 74 - 76  |   C   |
| 70 - 73  |   C-  |
| 67 - 69  |   D+  |
| 63 - 66  |   D   |
| 60 - 62  |   D-  |
|  0 - 59  |   F   |

## Readability Criteria for Source Code

Program readability is important because real­-world programs are read over and over again in the process of fixing bugs and adding new functionality.  I will evaluate the readability of your code according to the following set of criteria.

| Criterion | Description |
|-----------|-------------|
| Patterns | Does the code adhere to patterns? To what degree can you predict how functionality was implemented by remembering a pattern rather than reading code? |
| Organization | Is it easy to locate the file that contains specific implementation details?  Within a source code file is it easy to find the code implements specific functionality? |
| Expressive and clear naming | Do variables, functions and classes have names that clearly express their purpose in the program? |
| Clear responsibilities | Are responsibilities of functions, classes and other constructs clear and consistent with their names? Is the code structured to avoid reliance on side effects produced by functions? |
| Narrow scope | Are identifiers  (such as variables and function names) given as narrow a scope as possible? |
| Non-redundant | When 2 or more places inside a program need to perform the same activity, is that activity defined as a function and called as such from where it is needed? |
| Cleanliness | Have unnecessary variables and logic been removed from the code? |
| Assertions | Are assertions used to express and verify important preconditions and application state? |
| Errors | Is the code written to help determine the source of errors that may be otherwise difficult to determine? |
| Logical indentation | Does indentation show logical structure? |
| Consistent indentation | Does indentation follow a consistent policy? |
| Portable indentation | If tabs are used for indentation, are they used everywhere instead of spaces?<br><br> _Keep in mind that tabs display differently in different viewing and editing tools. This is a problem if you mix spaces with tabs to achieve indentation. If you use tabs, then make sure that you do not use spaces anywhere in your code to achieve indentation._ |
| Logical spacing | Does spacing show logical structure? |
| Consistent spacing | Does spacing follow a consistent policy? |
| Necessary comments | Are comments included when needed? |
| Unnecessary comments | Are superfluous comments omitted? Prefer assertions over comments to document your design. |
| Spelling | Are user-defined identifiers free of spelling errors? Are comments and other documentation free of spelling and grammatical errors? |
| Maximum specificity | Are there conditional expressions that can be made more specific?<br><br>example: x === -1 is more specific than x < 0<br><br>This criterion is similar to _narrow scope_ but I put it last because I prefer to violate this rule sometimes. |
| No warnings | Does your IDE and other build tools report warnings? Never ignore a warning and resist disabling warnings.  Disable only specific warnings that you are 100% sure can not be fixed reasonably in another way.  Warnings will save you a lot of time. |
| minimal workarounds | Does your code include workarounds for errors that you couldn't fully understand? If you believe something you wrote should work but doesn't, discover the source of the error rather than coding around it. However, some errors result from bugs in the operating system, browser or other runtime system you depend on, which requires a workaround.  It's a jungle out there. |

## Academic Integrity

Using free open source code written by others is standard practice in software engineering.
So you can include code written from others in your work, but make sure that you label it as such.

## Students with disabilities

If you are in need of an accommodation for a disability in order to participate in this class, please let me know as soon as possible and also contact Services to Students with Disabilities at UH-183, (909) 537-5238.
