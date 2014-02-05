Note: to prevent issues caused by build environment, it might be a good idea to run the full suite of tests on each build machine first.

##Start
1. Update version number in `__init__.py` in master
2. Commit and push changes

##Linux
1. Checkout master
2. Run `bash build.sh`
3. Run `bash make_docs.sh` (this does not currently work)
4. Commit changes

##Windows
1. Use Python 2.x >= 2.7.3
2. Checkout master
3. Run `build_win`
4. Add \windows directory, commit, push
5. Checkout Master
6. Run `python version.py`, then edit version.txt to change the version number to that of the current release
7. Commit and push changes

##Mac
1. Switch to new branch and checkout
2. Run `sudo python setup.py install`
3. Run `bash build_mac`
4. Add /mac directory, commit, push

##Cleanup
1. Remove old Mac Apps and Windows executables from the repository (to save space)