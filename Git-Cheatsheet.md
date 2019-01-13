#### Open project by
1. `cd` into the project directory.
2. `$ atom .`

***

#### To make a commit
0. `$ git status` to check status of files.
1. `$ git add .` add all changes to staging area to be ready to be committed.
2. `$ git commit -m "some commit message"` to commit the changes into a new commit with the message "some commit messages".
3. `$ git push origin master` push any new commits you have made in your local machine to a remote called `origin` (this is usually github), and the `master` branch on origin (default).

#### To make a new copy of your project onto a local computer.
1. `$ cd ~` to get to your home directory.
2. `$ git clone <-github link --->` 

***

#### Gems
`$ bundle install` to install configured gems for the project, you need to be in the root of the project directory.

#### Git pull from github
`$ git pull origin master`

#### Remove all current unstaged changes
`$ git checkout .`

#### Run rspec
`$ rspec`




