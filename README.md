GitHub 1:- 

git config --global user.name "majidtamboli45"

get config --global user.email "majidtamboli45@gmail.com"

mkdir P1

cd P1

git init

echo "# First Practical Implementation"> README.md

touch .gitignore

git commit -m "First Commit"

git add .

git commit -m "First Commit : add . (all)"

git remote add origin https://github.com/majidtamboli45/P1.git

git branch -M main

git branch -m main

git push -u origin main

git remote -v


____________________________________________________________________________________________________________________________________________________________


GitHub 2:-

git config --global user.name "majidtamboli45"
 
git config --global user.email "majidtamboli45@gmail.com"

cd P1

git init

git checkout main

git pull origin main

git checkout -b "majid"

ls

git branch

nano sample.txt

cat sample.txt

git add sample.txt

git commit -m "New updates"

git push -u origin "majid"
 
git checkout main

git merge majid

git status

git push origin main

cat sample.txt
