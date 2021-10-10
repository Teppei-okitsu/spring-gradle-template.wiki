```

plugins {
    id 'org.springframework.boot' version '2.5.4'
    id 'io.spring.dependency-management' version '1.0.11.RELEASE'
    id 'java'
    id 'groovy'
    id 'jacoco'
}
```
#### //file:noinspection GroovyAssignabilityCheck

no inspection = 「検査しない」だからGroovyの何かしらのチェックをしないって意味なのかも

#### plugins { id 'hoge'}

pluginsには、gradleコマンドで使用するためのプラグインを用意します。

例えば、`gradle complieJava` を実行してJavaのソースをコンパイルするためには、上記の javaプラグインが追加されている必要があります。

今回はSpringを使ったプロジェクトなので、[公式のリファレンス](https://spring.pleiades.io/spring-boot/docs/current/gradle-plugin/reference/htmlsingle/) を参考にし、以下をpluginsに追加する

> 典型的な Spring Boot プロジェクトでは、**groovy** 、**java**プラグインを最低限適用し、依存関係管理のために **io.spring.dependency-management: GitHub**プラグインを使用します

また、jacocoとあるが、これは [カバレッジツール](https://marublo.com/jacoco_otameshi) で、命令網羅、分岐網羅を計測し、HTML・XML・CSV出力してくれるツールを入れている。


```
group = 'com.gradle.example'
version = '1.0.0'
```
なんであるのかわからん。多分お約束ごと的な部分

```
sourceCompatibility = '11'
