#Adding IC2Classic to gradle

If you are a mod developer and you want to add IC2 classic into your build.gradle this page is for you.

First you need to add modmuss50's maven into your build script

    repositories {
        maven {
            name = "Modmuss50"
            url = "http://maven.modmuss50.me/"
        }
    }

You can see an example of this [here](https://github.com/TinyModularThings/IC2Classic/blob/master/build.gradle#L23): 

Then after than you want to add this into your buid.gradle

    dependencies {
        compile 'IC2Classic:IC2Classic:1.1.1.5-1:api'
    }

You can view a list of all the versions of IC2Classic [here](http://maven.modmuss50.me/IC2Classic/IC2Classic/)

Speigers Note: Thanks to Modmuss50 who helped me out.