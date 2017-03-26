## 2017-03-01, Martin

Working with feature branches was great considering the great tooling that comes from combining github with CI, i.e, automatic pull request merging. After I created a PR-request github combines all commits into a easily reviewable interface and also triggers a CI-run on the codebase as it would be after the merge. Thus, the PR also includes information about whether all tests would pass AFTER the merge. Great!

I realize that working with PR is only suitable for some larger-sized features where collisions on the master is to be avoided. That said, I think the size-threshold for switching to feature branches is quite low/early (in terms of feature size and number of parallell committers). 

We reviewed each others work. What I miss was being easily able to augment the PR with new commits. Perhaps that is possible, I will investigate it in the future.

### PR created
My notes from the code review of a PR from Apostolia: https://github.com/lindwaltz/course_se17_pig_latin/pull/26

### Overall code review reflections
As part of the overall code review I removed some unused features that came with the template we started from (i.e, end-to-end testing). Additionally, I cleaned up the folder structure (reducing the number of folders) and added code comments to [pigspeak.js](https://github.com/lindwaltz/course_se17_pig_latin/blob/master/src/lib/pigspeak.js). Finally, as you can see in the PR I submitted to Apostolia, I created the function `map_words :: string (string -> string)` that captures the process of applying a word-based transformation to a text without touching delimiters.

### What went well ?
I really liked how github merges the PR tentatively and displays information about the code resulting post-merge, and keeps this information updated in respect of the destination branch.

### What would you like to improve?
It would be nice it was easier to augment PR with new commits without closing the PR and creating a new one, or requiring that the original creator augments it. As it stood, there was a couple of tests failing. It would have been nice if I could have commited a fix into the PR and then merged, instead of as occured, I merged the failing PR and then commited fixes.

### What surprised you ?
How easy it was working with feature branches, I thought they would be much more heavyweight!
It's also nice that one can remove these branches from the source repository ("archived branches") once done, so they dont accumulate over time.

## Version v0.3
View the code after this assignment as [Version 0.3](https://github.com/lindwaltz/course_se17_pig_latin/tree/v0.3)