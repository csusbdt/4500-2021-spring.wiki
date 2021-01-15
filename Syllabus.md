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

For this course you define your own research and development project.

You can change your project along the way so if you don't know exactly what you want to do
at the beginning of the course it's not a problem.

The following is an example description of a possible project.
In your description, you can provide fewer or more details than shown in the example.

__Video game with cloud-based game saves (example project)__

1) _Game with scenes._  Create a Unity app within a Firebase project and construct a simple game comprised of multiple scenes. Each scene contains a button. When the user clicks the button, they go to the next scene.  When on the last scene, the button returns them to the first scene.
1) _Login._ Use Firebase authentication to require that users login to play the game.
1) _Cloud-based game saves._ Use Cloud Firestore to store the name of the scene the user is currently in.  When the user restarts the game, they should be placed in the scene from which they last exited the game.
1) _Refactor and extend._ Refactor and extend the game throughout the remainder of the semester.

Here are some other examples of projects:

* Build a single-player video game as a progressive web app.
* Build a single-player video game with WebAssembly.
* Build a Web app or mobile app to support a business. (Like for a relative, a friend or yourself.)
* Carry out research and experimentation to help with an app you are responsible for at work.
* Carry out research and experimentation with technologies you find interesting, such as virtual reality, React, Node.js, Laravel, Heroku, Swift, Android, Facebook, etc.
* Build a multi-platform app that demonstrates how users can interact with a single application state from the app running in different environments such as a web browser, Android app, iOS app, Chrome extension, etc.
* Construct experiments to learn the basics of programming internet-connected devices other than phones and computers.

Software development is a creative process. Develop your creativity by coming up with a project
that is meaningful to you and that is realistic given your current skill level and the time you expect to have available throughout the semester.  (Software developers are notorious for underestimating the amount of time needed to complete projects.)

Include your project description in each email that you send to me.
You can change the project description in each email submission to reflect changes to your goals and expected outcomes.

## Progress Reports

* Use email to report progress on the core assignments and the project assignment.
* Send progress reports to dturner@csusb.edu.
* If you are reporting progress on the project, include your project description in the email.
* Include a link to your source code repository in every email.

| Email subject heading |  Deadline  | Points |
|-----------------------|------------|:------:|
| Progress Report 1     |   Feb 4    |   8    |
| Progress Report 2     |   Feb 18   |   8    |
| Progress Report 3     |   Mar 4    |   8    |
| Progress Report 4     |   Mar 18   |   8    |
| Progress Report 5     |   Apr 1    |   8    |
| Progress Report 6     |   Apr 15   |   8    |
| Progress Report 7     |   Apr 29   |   8    |
| Progress Report 8     |   May 13   |   8    |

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

Program readability is important because code is read over and over again in the process of fixing bugs and adding new functionality.  The following is a description of the criteria I use for my own development projects.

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
| Minimal workarounds | Does your code include workarounds for errors that you couldn't fully understand? If you believe something you wrote should work but doesn't, discover the source of the error rather than coding around it. However, some errors result from bugs in the operating system, browser or other runtime system you depend on, which requires a workaround. |

## Academic Integrity

Using free open source code written by others is standard practice in software engineering.
So you can include code written from others in your work, but make sure that you label it as such.

## Students with disabilities

If you are in need of an accommodation for a disability in order to participate in this class, please let me know as soon as possible and also contact Services to Students with Disabilities at UH-183, (909) 537-5238.
