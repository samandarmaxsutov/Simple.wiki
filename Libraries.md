    //navigation
    implementation "androidx.navigation:navigation-fragment-ktx:2.5.3"
    implementation "androidx.navigation:navigation-ui-ktx:2.5.3"

//    room
    implementation "androidx.room:room-runtime:2.5.1"
    annotationProcessor "androidx.room:room-compiler:2.5.1"
    kapt "androidx.room:room-compiler:2.5.1"
    implementation 'com.google.code.gson:gson:2.10'

//    alerter
    implementation 'com.github.tapadoo:alerter:7.2.4'

---------------------------------------------------------
    id 'androidx.navigation.safeargs'
    id 'kotlin-kapt'
---------------------------------------------------------

buildscript {
    repositories {
        google()
    }
    dependencies {
        def nav_version = "2.5.3"
        classpath "androidx.navigation:navigation-safe-args-gradle-plugin:$nav_version"
    }
}
--------------------------------------------------------------
        maven { url 'https://jitpack.io' }
--------------------------------------------------------------

