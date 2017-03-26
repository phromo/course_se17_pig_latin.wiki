## Martin Svenson, 2017-03-26
I've reviewed two projects (the one above and below us in the course spreadsheet) and created pull requests for both
- https://github.com/GustavHager/pig-latinizer/pull/15
- https://github.com/laperss/wasp-software-course/pull/12

### Reflections
One project responded very quickly and accepted the pull request (laperss). The other project (GustavHager) has not merged the PR nor responded to any communication attempts despite weekly reminders. Finally, on 2017-03-20, they closed the PR without comment.

#### What went well?
Since we started with CI already at assignment 1, I've already commented on the nice benefits of CI. See Assignment 3 for instance.

#### What would you like to improve or do differently?
I'm pretty happy about how it all panned out. Perhaps a more minimal template would have been more suitable for this project since the code for building & testing the project is larger than the actual business code.

#### What surprised you?
It was annoying not getting a reply from one of the groups to my pull request, but I guess when working online with large groups of people you have to get used to many different communication styles.

### Martin's review of laperss/wasp-software-course
I reviewed https://github.com/laperss/wasp-software-course since the project *GustavHager* did not respond to communication attempts.

At the time of the review, they were somewhere in between v0.2 and v0.3, see https://github.com/laperss/wasp-software-course/tree/dae0d37a35cdfaf961e0233d898092b94ba07c74 for the reviewed version.

#### Building
First off, I had problems running the build tool. The project uses `buildit` which seems underdeveloped. It failed completely to run on Windows due to not generating correct runtime scripts. I switched to running on ubuntu, where it failed to run under python 3. Finally, I was able to get buildit running under python 2.7.

#### Running
running `./piglet.py` fails due to the `+x` permission missing on the file, so I fell back to using `python3 piglet.py`. After that, the command line version works and supports multiple words. Although it does not take into account delimiters such as `!,.`, so for instance `python3 piglet.py pelle hej test!` yields `ellepay ejhay est!tay`

#### Code
Overall the code is very clean, terse and highly readable. The per-word piglatin algorithm is at 12 lines and readable. The algorithm for handling sentences and text is at this stage very naive (splitting at spaces). It also has support for reading from a text file. 

### Overall assignment reflection
Q: *What is your general opinion on the assignment: Was it worthwhile? Too easy or too difficult? Do you have suggestions for improvements? How much of the optional tasks did you do? Document your reflections on the project wiki.*

**Background**: I've been using VCS for 16 years and DVCS for the last 8 years. As such, I'm very familiar with `push` `pull` `merge` and `rebase` workflows and team coordination. Additionally, I've been using and managing CI-servers on and off for 6 years.

I had not previously been tried yaml-based CI configuration that follows with the repository through forks and branches and I'm very happy with the experience as compared to *"disconnected"* CI-systems such as *Jenkins* or *TeamCity*. I have worked with tooling for pull requests, but since I lacked the yaml-CI connection, I had not seen it's full potential. Since this course, I've already started advocating such workflows at my company. Hence, I find this part of the course very worthwhile.

Additionally, I had not set up a full CI workflow for a modern javascript project. Also a nice experience.

Optional tasks done:
* merge vs. rebase
* code coverage
* continuous code coverage
* docker containers


# Version v.04
Runnable version https://lindwaltz.github.io/course_se17_pig_latin/

* `TODO - Tag as v0.4`
