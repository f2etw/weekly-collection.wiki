一份完整分享文的 yaml 檔資料如下
``` yaml
- permalink: https://fb.com/521085554595481_962465493790816
  time: 2016-03-17T10:47:30+0000
  sharer-name: Kim Wong
  sharer-id: 10152364923244567
  title: '完全學習Bootstrap 4 - Grid – INDER'
  link: http://inder.com.tw/learn-bootstrap-4-grid/
  cover: http://inder.com.tw/wp-content/uploads/2016/03/002.jpg
  resize: true
  intro: 'Kim Wong 以 Bootstrap 為例，於文中詳細地介紹常見 grid system 的排版方式…'
```

* 前四個 `permalink`, `time`, `sharer-name`, `sharer-id` 是必定會有的基本資料
* 若不是分享文，可能就沒有 `title`, `link` & `cover`，這三個若是為空，可以直接刪掉 property，不需留空值
* `resize` 這個是判斷 `cover` 需不需要縮圖的識別屬性，如果你覺得圖太大就加；不需要就整個刪掉
* `intro` 是拿來寫簡述的欄位，每則都要有

結構就是這樣，一切以輸出到頁面上的為主。

※ PS：  
若有特殊符號，請把整個值用單引號框起來，  
爆掉的狀況比較常發生在 `title` 跟 `intro`