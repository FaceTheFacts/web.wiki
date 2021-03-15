# Pull Requests

## Preparing your branch

### Linting and Style Guides

We use eslint and prettier to automagically format our code. ESlint also lints the code for Typescript errors.
There is a npm script for this purpose. Simply run `npm run lint` and you're good to go.

If you want more control over the process, you can always run eslint and prettier manually like so:

```bash
# From the project root
# To use eslint run
npx eslint . --fix --ext .tsx

# To use prettier run
npx prettier --config .prettierrc.json -w .
```

### Merging a feature branch back into develop after completion

```bash
# If you haven't already checkout the feature branch (here aptly 
# named 'feature-branch') that you want to merge
git checkout feature-branch

# git status is always a good idea
git status

# commit everything untracked or staged
# then checkout the develop branch
git checkout develop

# pull the latest changes
git pull

# go back to your feature branch
git checkout feature-branch

# now merge the latest version of the develop branch into your feature branch
git merge develop

# depending on how many changes you and other devs have made,
# there will be a few merge conflicts you have to resolve
# VSCode has a built in ui for this.

# after that's done, all that's left is pushing your latest commits to origin
# and you're ready to submit a pull request
git push origin feature-branch
```

After you have developed your contribution, it is time to create a pull request. Pull requests follow a similar naming scheme to branches, only with different formatting and the omission of the issue number (the pull request will be linked to the issue directly). In addition to the category, please include the area you worked on in the pull request title as well. The areas are separated into the different screens and components used. When working on a whole screen, the screen name as outlined below suffices, when your work is concentrated on a specific part of this screen, please use the part names as outlined below.

Example pull request titles:

- `[Feature] Controversies: Random Spotlight`
- `[Bug] Scan: Merkel scanned as Amthor`

## Areas

- Profile
  - Controversies
  - Biography
  - SideJobs
- Votes
  - Overview
  - Details
- Discover
  - Scan
  - Search
- ElectionChances
  - FirstVote
  - SecondVote