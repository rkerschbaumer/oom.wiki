1. open command prompt
2. `cd path\to\your\repository`
  ![](https://github.com/bicoom/oom/blob/master/wiki/lesson1/commit0.png)
3. `git status`
  ![](https://github.com/bicoom/oom/blob/master/wiki/lesson1/commit1.png)
  shows you that the files you added (folder tasks/T1.6) are not yet tracked by git version control
  ![](https://github.com/bicoom/oom/blob/master/wiki/lesson1/commit2.png)
4. `git add -A` will add all new files to version control
  ![](https://github.com/bicoom/oom/blob/master/wiki/lesson1/commit3.png)
5. `git status` now shows you that the files have been added
  ![](https://github.com/bicoom/oom/blob/master/wiki/lesson1/commit4.png)
6. `git commit -m "add project T1.6"` will commit all changes to your local repository
  never forget to specify a commit message (-m)
  ![](https://github.com/bicoom/oom/blob/master/wiki/lesson1/commit5.png)
  ![](https://github.com/bicoom/oom/blob/master/wiki/lesson1/commit6.png)
7. finally, push your local commits to the remote repository at github
  `git push`
  ![](https://github.com/bicoom/oom/blob/master/wiki/lesson1/commit7.png)
  ![](https://github.com/bicoom/oom/blob/master/wiki/lesson1/commit8.png)
8. if you look at your repository's github page, you see your changes
  ![](https://github.com/bicoom/oom/blob/master/wiki/lesson1/commit9.png)