Jetpack Compose の導入に際して gradle 周り(ビルド環境の設定）でトラブルが起きることがある.
その際の作業メモ.

1. Gradle が Java11 を要求するのだけど?
最新の環境では Java11 が必要になるので JDK11 を導入する.
ダウンロードは Oracle のサイトから。<br>
https://www.oracle.com/jp/java/technologies/javase-jdk11-downloads.html

2. Gradle を変更する
/project/app/ の build.gradle を開き Java1.8 の設定部分を Java11 になるよう以下のように変更する.<br>
※ /project 直下ではない.
```xml
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_11
        targetCompatibility JavaVersion.VERSION_11
    }
    kotlinOptions {
        jvmTarget = '11'
        useIR = true
    }
```
3. jcenter を外す
今のところ gradle 7.x 以降では buildscript に jcenter が含まれていると警告ではなくエラーになるので我慢して削除する

```xml
    // 削除すると google と mavenCentral だけになる
    repositories {
        google()
        mavenCentral()
    }
```

4. Kotlin のバージョンを 1.4.30 に変更する
Jetpack Compose は Kotlin 1.5.0 の前に登場しているので、AS Canary 15 では対応していません.

```
e: This version (1.0.0-alpha13) of the Compose Compiler requires Kotlin version 1.4.30 but you appear to be using Kotlin version 1.4.32 which is not known to be compatible. Please fix your configuration (or suppressKotlinVersionCompatibilityCheck but don't say I didn't warn you!).
```

手元で試したところ、特に問題はなかったのですが AS 4.2.x もリリースされたので対応されるまでは一旦 1.4.30 にダウングレードするなどの対応が必用です.
上のメッセージの通り build Gradle でエラーになるのでコードがコンパイルされませんので何かしらに対応が必用です.

こんな感じ.
```xml
    dependencies {
        classpath "com.android.tools.build:gradle:7.0.0-alpha15"
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:1.4.30"

        // NOTE: Do not place your application dependencies here; they belong
        // in the individual module build.gradle files
    }

```


