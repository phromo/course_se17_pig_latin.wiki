## 2017-02-20, Martin
We started off the session by having an hour long VOIP-conversation. First going through the tech. stack set up in iteraction 1 and finally having the brainstorming session regarding issues. 

We split the work so that A. started on translation for a single word while M. started on translating sentences (with a dummy in place for the 1-word algorithm). We agreed on pushing whenever we had 'atomic changes' - i.e, commits that made sense by themselves. Since the features we were developing were pretty basic, we ended up mostly commiting various framework fixes (changing lint style) while working on our separate issues. I ended up finishing my feature a bit after A, so I had to do the grunt of the merge work, but it took no longer than 2 minutes, by running:
- `git stash`
- `git pull --rebase`
- `git stash pop`
- `git mergetool`

And interactively merging, I was quickly able to commit again.

***

## Apostolia
In this iteration we started implementing the features we defined, using unit testing. I implemented simple features, trying to familiarize with javascript and unit tests. The project set-up was very interactive during development, which made the task much easier and we were committing when all tests were passing. 

Committing, pulling and pushing using the basic recipe presented in the lecture wasn't a problem.

This interactive, test-driven development proved to be very efficient. At this point, more knowledge on javascript and unit testing from my side, would have speed up and increase my contributions.

## Version v0.2
View the code after this assignment as [Version 0.2](https://github.com/lindwaltz/course_se17_pig_latin/tree/v0.2)