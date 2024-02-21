### Permission Screen:
This screen allow user to grant the essential permission to use this app.
![Permission screen](https://github.com/ValentedVishalParmar/FaceDetection/blob/%23FD-1-ui-and-ml-kit-integration/app%20screenshoots/splash_screen_screenshot_20240221_095647.png)

**A] Source Code Files:**
1. [SplashActivity.kt](https://github.com/ValentedVishalParmar/FaceDetection/blob/%23FD-1-ui-and-ml-kit-integration/app/src/main/java/com/vishal/facedetection/view/activity/SplashActivity.kt)
2. [activity_splash.xml](https://github.com/ValentedVishalParmar/FaceDetection/blob/%23FD-1-ui-and-ml-kit-integration/app/src/main/res/layout/activity_splash.xml)

**B] Features and Flow of this screen:**
- This screen holds for 2 seconds and check the all permission are granted to use this app or not.
- if yes it will redirect user on face detection screen [FaceDetectionActivity.kt](https://github.com/ValentedVishalParmar/FaceDetection/blob/%23FD-1-ui-and-ml-kit-integration/app/src/main/java/com/vishal/facedetection/view/activity/FaceDetectionActivity.kt) else on permission screen [PermissionActivity.kt](https://github.com/ValentedVishalParmar/FaceDetection/blob/%23FD-1-ui-and-ml-kit-integration/app/src/main/java/com/vishal/facedetection/view/activity/PermissionActivity.kt).