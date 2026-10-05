This guide collects the steps that should be done taken when publishing a new release. It targets developers at JAM Software.

1. Create a new branch of our mono-repo
2. Use the current state of the master branch there
3. run all unit and UI level tests of the 3 major products
4. If test fail verify if this is related to the new version of Virtual TreeView
5. Make sure the unit tests of Virtual TreeView succeeded
6. [Draft a new release](https://github.com/JAM-Software/Virtual-TreeView/releases/new)
7. Use V8.X.Y fpr the release name as well as for the new tag.
8. Click "Generate release notes", then "Publish release".
9. Publish the new release on DPM.