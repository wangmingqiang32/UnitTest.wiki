# Junit
## 環境準備
### 1.pom.xmlにjar包を導入します
`<dependency>`
    `<groupId>org.jetbrains.kotlin</groupId>`
    `<artifactId>kotlin-test-junit5</artifactId>`
    `<version>1.3.61</version>`
    `<scope>test</scope>`
`</dependency>`

### 2.ライブラリをプロジェクトに追加します
使い方：プロジェクト名→Build Path→Add Libraries→Junit→Junit5選択
### 3.ユニットテスト作成
必要な注釈追加：
@RunWith(SpringRunner::class)
＠Test
* Controller 類別作成方法

![](https://github.com/wangmingqiang32/UnitTest/blob/master/images/controller.png)

* Service 類別作成方法

![](https://github.com/wangmingqiang32/UnitTest/blob/master/images/service.png)

* ユニット方法実行
方法選択→RunAs→Kotlin Junit Test

![](https://github.com/wangmingqiang32/UnitTest/blob/master/images/image-20191217-105430.png)
