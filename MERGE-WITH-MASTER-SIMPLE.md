How to merge to master for newbies! Short version: If there is a conflict use this command:
 git mergetool --tool=meld


 maiex-01:~/Repo/optimore/tabu> git branch
   dev
 '* devres
   master
 maiex-01:~/Repo/optimore/tabu> git checkout -b mergeres
 M	src/main/tabu/tabumain.m
 Switched to a new branch 'mergeres'
 maiex-01:~/Repo/optimore/tabu> git merge master
 error: Your local changes to 'src/main/tabu/tabumain.m' would be overwritten by merge.  Aborting.
 Please, commit your changes or stash them before you can merge.
 maiex-01:~/Repo/optimore/tabu> git add --all
 maiex-01:~/Repo/optimore/tabu> git commit -m "Minimal updates to tabu iterations" 
 [mergeres 3c29d4b] Minimal updates to tabu iterations
 4 files changed, 10059 insertions(+), 2 deletions(-)
 create mode 100644 target/logs/log_2015-11-05T08-23-35
 create mode 100644 target/logs/log_2015-11-05T08-27-00
 create mode 100644 target/results/results_2015-11-05T08-23-35/tabu
 create mode 100644 target/results/results_2015-11-05T08-27-00/tabu


 maiex-01:~/Repo/optimore/tabu> git merge master
 Auto-merging src/main/tabu/DoAction.m
 CONFLICT (content): Merge conflict in src/main/tabu/DoAction.m
 Auto-merging src/main/tabu/tabumain.m
 CONFLICT (content): Merge conflict in src/main/tabu/tabumain.m
 Automatic merge failed; fix conflicts and then commit the result.


 maiex-01:~/Repo/optimore/tabu> git mergetool --tool=meld
 Merging the files: src/main/tabu/DoAction.m
 src/main/tabu/tabumain.m

 Normal merge conflict for 'src/main/tabu/DoAction.m':
   {local}: modified
   {remote}: modified
 Hit return to start merge resolution tool (meld):