gradle集成依赖 compile 'com.github.jiangzhilin:androidUtils:1.0@aar'
主项目需要引入主依赖 compile 'com.android.support:cardview-v7:26.0.0-alpha1'
项目根gradle 引入     
dependencies {
        classpath 'com.android.tools.build:gradle:2.3.3'
        classpath "com.jfrog.bintray.gradle:gradle-bintray-plugin:1.7.3"
        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }
}

allprojects {
    repositories {
        google()
        jcenter()

        maven { url "https://jitpack.io" }
    }
}


