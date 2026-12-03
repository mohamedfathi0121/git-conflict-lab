# Set your Git commit identity

Open a terminal. Replace the example name and email with values you want attached to commits:

```sh
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

The global setting applies to repositories you create on this computer. These are commit labels, not GitHub sign-in credentials. To check them, run `git config --global --list`. To use a GitHub no-reply email, find it in GitHub Settings → Emails.
