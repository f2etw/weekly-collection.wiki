一份完整分享文的 yaml 檔資料如下
```yaml
- permalink: 'https://fb.com/521085554595481_971724509531581'
  time: '2016-03-29T14:06:19+0000'
  sharer-name: 'Rplus Chen'
  sharer-id: '903912066343244'
  title: 'Colection #000'
  link: 'http://www.f2e.tw/weekly-collection/collection/000/'
  cover: 'https://avatars2.githubusercontent.com/u/8252114?s=300'
  resize: true
  intro: '本週刊試刊號於前端社團的宣傳貼文…'
```

* 前四個 `permalink`, `time`, `sharer-name`, `sharer-id` 是必定會有的基本資料
* 若不是分享文，可能就沒有 `title`, `link` & `cover`，這三個若是為空，可以直接刪掉 property，不需留空值
* `resize` 這個是判斷 `cover` 需不需要縮圖的識別屬性，如果你覺得圖太大就加；不需要就整個刪掉
* `intro` 是拿來寫簡述的欄位，每則都要有

結構就是這樣，一切以輸出到頁面上的為主。

※ PS：  
若有特殊符號，請把整個值用單引號框起來，  
爆掉的狀況比較常發生在 `title` 跟 `intro`，只不過通通加上也是種安全規避的方式~