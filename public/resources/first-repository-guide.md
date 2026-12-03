# First GitHub repository checklist

## Create the online repository

On GitHub, select New repository. Use a clear name such as `branchwise-lab`, choose Private for a practice project, and leave README, .gitignore, and license unchecked so the repository is empty.

## Create the first local snapshot

Download and extract one experiment starter pack. Open a terminal in that extracted folder and run:

```sh
git init
git branch -M main
git add .
git commit -m "Start branching experiment"
```

`git init` starts tracking history in this folder. `git add .` stages its files for the next snapshot. `git commit` records that snapshot locally.

## Connect to GitHub

Copy the HTTPS URL from the repository's Code button. Replace the example URL:

```sh
git remote add origin https://github.com/YOUR-USERNAME/branchwise-lab.git
git push -u origin main
```

Refresh GitHub and confirm the files appear. The first push may ask you to authenticate in a browser.

## Bring in the second developer

Open repository Settings → Collaborators, invite the second developer by username, and ask them to accept. They should clone the project into their own separate folder with `git clone REPOSITORY-URL`.
