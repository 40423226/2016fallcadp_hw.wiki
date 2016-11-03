<h2>指令</h2>
<p>切換到2016fallcadp_hw的分支</p>
<pre>cd <u>分支名稱</u>
(例如:cd 2016fallcadp_hw)</pre>

<p>回到上一個分支</p>
<pre>cd ..</pre>

<p>會新建一個40423226的資料夾,並把遠端資料存在裡面</p>
<pre>git clone <u>倉儲網址</u> <u>分支名稱</u>
(例如:git clone https://github.com/40423226/2016fallcadp_hw.git 40423226)</pre>

<p>檢查分支</p>
<pre>git branch</pre>

<p>建立一個gh-pages名稱的分支</p>
<pre>git branch <u>分支名稱</u>
(例如:git branch gh-pages)</pre>

<p>切換到指定的gh-pages分支</p>
<pre>git checkout <u>分支名稱</u>
(例如:git checkout gh-pages)</pre>

<pre>git add -A</pre>

<pre>git commit -m"<u>改版內容</u>"
(例如:git commit -m"yen.leo update")</pre>

<p>推送進端資料到遠端,並且指定推送到gh-pages的分支</p>
<pre>git push origin <u>分支名稱</u>
(例如:git push origin gh-pages)</pre>

<pre>git pull</pre>

<p>收尋該檔案名稱,並逐一確認是否刪除</p>
<pre>git rm <u>檔案名稱</u></pre>

<p>回到之前072e3af的版本資料</p>
<pre>git reset --hard <u>版本代碼</u>
(例如:git reset --hard 072e3af)</pre>

<p>直接刪除所有該檔案名稱的檔案</p>
<pre>git rm <u>檔案名稱</u> -f</pre>

<p>用40423226的名稱把https://github.com/40423226/2016fallcadp_hw的倉儲加入為子模組</p>
<pre>git submodule add -b gh-pages <u>子模組網址</u> <u>子模組名稱</u>
(例如:git submodule add -b gh-pages https://github.com/40423226/2016fallcadp_hw 40423226)</pre>

<p>更新子模組的資料,甚至更新子模組裡子模組的資料</p>
<pre>git submodule update --init --recursive</pre>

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
