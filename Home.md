<h1>指令</h1>
cd <u>分支名稱</u>
切換分支
cd ..
回到上一個分支
git clone <u>倉儲網址</u> <u>分支名稱</u>
(例如:git clone https://github.com/40423226/2016fallcadp_hw.git 40423226)
會新建一個40423226的資料夾,並把遠端資料存在裡面
git add -A
git commit -m"<u>改版內容</u>"
(例如:git commit -m"yen.leo updata")
git push origin <u>分支名稱</u>
(例如:git push origin gh-pages)
推送進端資料到遠端,並且指定推送到gh-pages的分支
git pull
git rm <u>檔案名稱</u>
收尋該檔案名稱,並逐一確認是否刪除
git rm <u>檔案名稱</u> -f
直接刪除所有該檔案名稱的檔案
git submodule add -b gh-pages <u>子模組網址</u> <u>子模組名稱</u>
(例如:git submodule add -b gh-pages https://github.com/40423226/2016fallcadp_hw 40423226)
用40423226的名稱把https://github.com/40423226/2016fallcadp_hw的倉儲加入為子模組

*斜體文字*, 以及 `單線文字`
*斜體文字* <td>*斜體文字*</td>
**粗體文字** 
<pre><b>粗體字</b></pre>

<code><h3>這裡是 Wibibi 標題 H3 所呈現的效果<br></h3></code>