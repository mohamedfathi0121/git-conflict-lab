# Two developer branching checklist

1. Both developers clone the same GitHub repository into separate folders.
2. Before starting, both run `git switch main` and `git pull origin main`.
3. Developer A creates `feature/login-ui`; Developer B creates `feature/login-validation` from the same main commit.
4. Each edits the shared `login.js` return logic differently, stages and commits only their change, then pushes their branch.
5. For the conflict demonstration, integrate A first. B then fetches/pulls the updated main and merges main into B's feature branch. Resolve the conflict in the editor and test the result.
6. Record every sync from main separately from every merge into main.

Commands shown in the website are examples for each developer to run in their own terminal. Do not share one working folder or copy another person's `.git` directory.
