# Git Create a new branch
* git checkout -b pri_temp1 ---> creates a new branch copied from master
* git checkout origin/pri_222 -b pri999 ---> creates a new branch from pri222 
* git push origin pri_temp1  ---> creates a new branch remotely

* git branch ---> tell which branch
* git checkout branch_name ---> switches branch
* git 

# Git Common Cmds
git add .  ----> means all

git add name

git add -u  all updated files

git add --help  

git commit -m "comments"

git push origin 

# Creating a New Git Project
echo "# tutorial" >> README.md

git init

git add README.md

git commit -m "first commit"

git remote add origin https://github.com/priyankajalal/tutorial.git

git push -u origin master
