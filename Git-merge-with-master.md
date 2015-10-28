`# This is a tutorial on how to merge devisak branch with master on testgui repository:`

``Check what branches are on the local machine:``
   ``121	8:45	git branch``
   ``* master ``

`If your local machine does not have the branch which should be merged (devisak) then create a listing for it:`

   ``121	8:45	git branch -l devisak``

`Checkout the branch:`
   ``123	8:45	git checkout devisak``


`Get the code that should be merged`
   ``124	8:46	git pull origin devisak``

`(If you already have the data then checkout devisak and continue here)`
   ``128	8:46	git merge master``
   ``Already up-to-date.``

   ``129	8:47	git checkout master``
   ``Switched to branch 'master'``

   ``130	8:47	git merge devisak``
   ``Updating 5319879..55916e0``
   ``Fast-forward``
   ``src/main/matlab/Attributegenerator_norm.m          |   14 +``
   ``src/main/matlab/Attributegenerator_uniform.m       |   15 +``
   `..... LOTS AND LOTS OF LINES .....`

   ``133	8:47	git status``
   ``# On branch master``
   ``# Your branch is ahead of 'origin/master' by 10 commits.``
   ``#``

   ``134	8:47	git pull origin master``
   ``From github.com:optimore/guitest``
   ``* branch            master     -> FETCH_HEAD``
   ``Already up-to-date.``

   ``135	8:47	git push origin master``
   ``Counting objects: 7, done.``
   ``Delta compression using up to 8 threads.``
   ``Compressing objects: 100% (3/3), done.``
   ``Writing objects: 100% (3/3), 372 bytes, done.``
   ``Total 3 (delta 2), reused 0 (delta 0)``
   ``To git@github.com:optimore/guitest.git``
   ``5319879..55916e0  master -> master``


   `DONE!`