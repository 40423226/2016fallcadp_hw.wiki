<h2>使用環境設定</h2>
<pre>
git config --global http.proxy http://proxy.mde.tw:3128
git config --global https.proxy http://proxy.mde.tw:3128
git config --global user.email "40423226@gm.nfu.edu.tw"
git config --global user.name "40423226"</pre>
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
<h2>子模組</h2>
<p>用40423226的名稱把https://github.com/40423226/2016fallcadp_hw的倉儲加入為子模組</p>
<pre>git submodule add -b gh-pages <u>子模組網址</u> <u>子模組名稱</u>
(例如:git submodule add -b gh-pages https://github.com/40423226/2016fallcadp_hw 40423226)</pre>
<p>更新子模組的資料,甚至更新子模組裡子模組的資料</p>
<pre>git submodule update --init --recursive</pre>