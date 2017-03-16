## 2017-01-16, Martin
I'm familiar with CI tools and technology stacks in C#, python, ruby, java, etc. For this project I wanted to take the opportunity to further familiarize myself with the language that will eventually rule the world: javascript (whether you like it or not).

In a world of ecosystems, being able to utilize community work is key. Therefore, I started out using a "full" project templating system called vue-cli (built for use with the Vue UI framework). Using this scaffold command asks me for project name and license, and then creates a skeleton structure with everything configured, including package management, build tools, unit and end-to-end testing.

On top of this I added a CircleCI as the CI-as-a-service offering since it seemed less bloated compared to Travis. Fiddling around a bit with the Hello world sample I generated the skeleton with a library file `pigspeak.js` for defining business logic, `Hello.vue` for the main UI, and `pigspeak.spec.js` for the rspec-style unit tests.

All set for further work!


***

## Apostolia
My background on version control systems is on centralized version control and especially subversion. I had no previous experience on using git, unit testing and continuous integration tools, and this project is an opportunity to learn more and use them, as well as to get a first contact with javascript.  

Martin had complete knowledge on how to set-up the tools and project's work-flow, and explained me everything in detail. I faced some problems installing dependencies - especially npm (I run fedora 22 on my machine), but apart from this, building and running the initial product on my computer was easy - as well as committing, pushing and pulling from the repository was pretty straightforward. 

We then had a brainstorming session to identify features and set them as issues. Martin proposed to use [Waffle](https://waffle.io/lindwaltz/course_se17_pig_latin) as a project management solution, which I found to be a very handy tool. 

At this point, I was mostly impressed by the variety of tools available, helping setting up projects and their pipeline

## Version v0.1
View the code after this assignment as [version 0.1](https://github.com/lindwaltz/course_se17_pig_latin/tree/v0.1)