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