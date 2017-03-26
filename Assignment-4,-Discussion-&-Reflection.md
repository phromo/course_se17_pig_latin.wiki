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

I had not previously tried yaml-based CI configuration that follows with the repository through forks and branches and I'm very happy with the experience as compared to *"disconnected"* CI-systems such as *Jenkins* or *TeamCity*. I have worked with tooling for pull requests, but since I lacked the yaml-CI connection, I had not seen it's full potential. Since this course, I've already started advocating such workflows at my company. Hence, I find this part of the course very worthwhile.

Additionally, I had not set up a full CI workflow for a modern javascript project. Also a nice experience.

Optional tasks done:
* merge vs. rebase
* code coverage
* continuous code coverage
* docker containers

***

## Apostolia

In this iteration I also reviewed the code of https://github.com/laperss/wasp-software-course, for comparison reasons with my partner in terms of building and running the code. 

I'm running fedora 22 (with python2.7) and following the project's instructions I was able to install buildit and run the code, which at this point supports multiple words and file input, but no punctuation support as Martin has pointed out.
  
I focused in their issue #7 https://github.com/laperss/wasp-software-course/issues/7, which is about implementing rövarspråket. The procedure I followed was:
1. `git clone https://github.com/laperss/wasp-software-course.git`
2. `git checkout -b rovarspraket`
3. Implemented a rovarspraket() in piglet.py and modified main() so it included a -r or --rovar option. At this point I kept it simple and implement the functionality just for the command line words, and no file support. Everything is working in my local branch, and behaves as expected. 
4. No new files added.
5. `git commit -am "Implement rövarspråket for list of words in command line, no file support yet. Fixes partially issue #7."`
6. `git push origin rovarspraket`
7. I get the following error: 
_remote: Permission to laperss/wasp-software-course.git denied to apostoliaTsirikoglou.
fatal: unable to access 'https://github.com/laperss/wasp-software-course.git/': The requested URL returned error: 403_

I tried to fix the error by mostly trying fixes from http://stackoverflow.com/questions/7438313/pushing-to-git-returning-error-code-403-fatal-http-request-failed. Unfortunately I cannot not make it work and push my branch to their origin and do a PR. 

Any help would be valuable, so I can send them a PR with my contribution.

### Overall assignment reflection

The assignment was definitely worthwhile. It taught me a lot about git (that I didn't know, my background is poor on this direction) and gave me a first contact on CI and javascript. I definitely need to work and familiarize more on unit testing and CI. 

The level of difficulty was easy/medium, given that Martin set up the tools and pipeline and provided valuable help in any problem occurred and whenever I was lacking experience. Without a mentor it would have been difficult for me. 

I also like the fact that I was able to see other approaches to solution from the rest of the teams. All 'n all, it was a useful assignment that motivated me to want to learn and use more VCS, realizing its importance. 


# Version v.04
Runnable version https://lindwaltz.github.io/course_se17_pig_latin/

* `TODO - Tag as v0.4`
