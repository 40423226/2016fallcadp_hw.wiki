<h2>指令</h2>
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

<h2>HTML文字</h2>
<h1>h1</h1>
<h2>h2</h2>
<h3>h3</h3>
<h4>h4</h4>
<h5>h5</h5>
<h6>h6</h6>
<pre>
&lt;h1>h1&lt;/h1>
&lt;h2>h2&lt;/h2>
&lt;h3>h3&lt;/h3>
&lt;h4>h4&lt;/h4>
&lt;h5>h5&lt;/h5>
&lt;h6>h6&lt;/h6>
</pre>

<p align="center">置中</p>
<pre>&lt;p align="center">置中&lt;/p></pre>
<p align="right">靠右</p>
<pre>&lt;p align="right">靠右&lt;/p></pre>
<p><b>粗體</b></p>
<pre>&lt;b>粗體&lt;/b></pre>
<p><i>斜體</i></p>
<pre>&lt;i>斜體&lt;/i></pre>
<p><u>底線</u></p>
<pre>&lt;u>底線&lt;/u></pre>
