If you wish to submit a pull request you'll need to merge this repo into an existing Cordova Project and then make changes to the source files.

Here are the steps to create a local master copy of this repo:

```
cordova create cordova-geo com.esri.cordova.geolocation AdvancedGeolocation
cd cordova-geo/
cordova platform add android
cd platforms/android/
git clone https://github.com/andygup/cordova-plugin-advanced-geolocation.git temp
mv temp/.gitignore .
mv temp/.git .
rm -rf temp
git reset --hard HEAD # git will think you deleted all the important files
git status # most likely there will be a MainActivity.java untracked

# Do a test build 

bash cordova_create2.sh

# Go and modify config.xml. Change content element to <content src="sample-map.html" />
```