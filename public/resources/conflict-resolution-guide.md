# Resolve the login.js merge conflict

Git reports a conflict when both sides changed overlapping lines and cannot choose automatically. Open the named file in your editor. Conflict markers look like this:

```text
<<<<<<< HEAD
your current branch's version
=======
the incoming branch's version
>>>>>>> other-branch
```

Decide the correct combined behavior. Edit the file so only valid JavaScript remains; remove all marker lines. Save it, run the project's relevant checks (for the starter, inspect the function and try valid/missing credentials), then stage and complete the merge:

```sh
git add login.js
git commit -m "Resolve login validation conflict"
```

If you have not committed and need to cancel the merge, run `git merge --abort`. This abandons merge-resolution edits; save unrelated work first.
