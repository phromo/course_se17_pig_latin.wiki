## 2017-02-20, Martin
We started off the session by having an hour long VOIP-conversation. First going through the tech. stack set up in iteraction 1 and finally having the brainstorming session regarding issues. 

We split the work so that A. started on translation for a single word while M. started on translating sentences (with a dummy in place for the 1-word algorithm). We agreed on pushing whenever we had 'atomic changes' - i.e, commits that made sense by themselves. Since the features we were developing were pretty basic, we ended up mostly commiting various framework fixes (changing lint style) while working on our separate issues. I ended up finishing my feature a bit after A, so I had to do the grunt of the merge work, but it took no longer than 2 minutes, by running:
- `git stash`
- `git pull --rebase`
- `git stash pop`
- `git mergetool`

And interactively merging, I was quickly able to commit again.
