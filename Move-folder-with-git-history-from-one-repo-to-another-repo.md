# Prepare the folder to move with only itself and its history left under cloneA/myrepoA
1. mkdir cloneA && cd cloneA  -- under the local git folder, 
2. git clone https://github.com/ojbc/myrepoA.git
3. cd myrepoA
4. git filter-repo --path shared/ojb-spillman-common/  --needs to install git-filter-repo
5. ls (the folder should contain only the shared/ojb-spillman-common and git log will show only its history now)

# Merge the files into the new repository B.
6. go back to the git folder
7. mkdir cloneB && cd cloneB 
8. git clone https://github.com/ojbc/myrepoB.git
9.  cd myrepoB
10. git remote add temp ../../cloneA/myrepoA
11. git pull temp master --allow-unrelated-histories 
12. git push
13. git remote rm temp