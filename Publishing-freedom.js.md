## freedom.js release process
***

1. Make sure master is stable, your tree is clean, and that grunt passes.
2. ``` git checkout v0.4 ```, or the current release branch.
3. ``` git pull origin master ```
4. Create a commit for the new version. Edit version numbers in package.json and bower.json
First line of the commit should be the version, e.g v0.4.8
5. ``` npm publish ```
6. ``` git tag -s v0.4.8 ```
First line of the tag should be the version
Subsequent lines should include notable changes from previous version.
Note that releases so far have all been signed by Will's C0369345 key.
7. ``` git push origin --tags ```
8. ``` git push origin v0.4 ```
9. ``` git checkout master ```
10. ``` git pull origin v0.4 ```
11. ``` git push origin master ```
