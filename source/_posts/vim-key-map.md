---
title: 'Vim key-map'
date: 2015-11-25 00:00:00
banner: /res/vim-keymap-banner.jpg
categories:
  - 自用笔记
tags:
  - Vim
  - 笔记
---
{% raw %}
<p>　　我个人对<code>Vim</code>的强大其实并不是太熟悉，只是勉强会用一些基本的操作（甚至都算不上基本）。但是Mac上最方便的编辑器大概就是<code>Vim</code>了，所以还是决定记录一下常用的<code>Vim</code>命令，多用总会慢慢熟练的。</p>
{% endraw %}

<!-- more -->

{% raw %}
<h2 id="退出命令">退出命令</h2><ul>
<li><code>:wq</code> 保存并退出</li>
<li><code>ZZ</code> 保存并退出</li>
<li><code>:q!</code> 强制退出并忽略所有更改</li>
<li><code>:e!</code> 放弃所有修改，并打开原来文件。</li>
</ul>
<h2 id="插入命令">插入命令</h2><ul>
<li><code>i</code> 在当前位置生前插入</li>
<li><code>I</code> 在当前行首插入</li>
<li><code>a</code> 在当前位置后插入</li>
<li><code>A</code> 在当前行尾插入</li>
<li><code>o</code> 在当前行之后插入一行</li>
<li><code>O</code> 在当前行之前插入一行</li>
</ul>
<h2 id="光标移动">光标移动</h2><ul>
<li><code>h</code> <code>j</code> <code>k</code> <code>l</code> ：左 下 上 右</li>
<li><code>w</code>：光标以单词向后移动 </li>
<li><code>nw</code>：光标向前后动n个单词 光标到单词的第一个字母上</li>
<li><code>b</code>：与<code>w</code>相反，以单词向前移动</li>
<li><code>$</code>：移动光标到行尾</li>
<li><code>n$</code>：移动到第n行的行尾</li>
<li><code>0</code>（数字）：移动光标到行首</li>
<li><code>%</code>：移动到与制匹配的括号上去（），{}，[]，&lt;&gt;等</li>
<li><code>nG</code>：移动到第n行上</li>
<li><code>G</code>：移动到最后一行</li>
<li><code>gg</code>：移动到文件开头</li>
</ul>
<h2 id="查找命令">查找命令</h2><ul>
<li><code>/word</code>　　查找word，按<code>n</code>健查找下一个，按<code>N</code>健查找前一个。</li>
<li><code>?word</code>　　查找word，反向查找，按<code>n</code>健查找下一个，按<code>N</code>健查找前一个。</li>
<li><strong>查找很长的词，如果一个词很长，键入麻烦，可以将光标移动到该词上，按<code>*</code>或<code>#</code>键即可以该单词进行搜索，相当于<code>/</code>搜索。而<code>#</code>命令相当于<code>?</code>搜索。</strong></li>
</ul>
<h2 id="替换命令">替换命令</h2><ul>
<li><code>ra</code> 将当前字符替换为a，当期字符即光标所在字符。</li>
<li><code>:s/old/new/</code> 用old替换new，替换当前行的第一个匹配</li>
<li><code>:s/old/new/g</code> 用old替换new，替换当前行的所有匹配</li>
<li><code>:%s/old/new/</code> 用old替换new，替换所有行的第一个匹配</li>
<li><code>:%s/old/new/g</code> 用old替换new，替换整个文件的所有匹配</li>
<li><code>:10,20 s/^/    /g</code> 在第10行知第20行每行前面加四个空格，用于缩进。</li>
<li><code>ddp</code> 交换光标所在行和其下紧邻的一行。</li>
</ul>
<h2 id="撤消和重做">撤消和重做</h2><ul>
<li><code>u</code> 撤销（Undo）</li>
<li><code>U</code> 撤销对整行的操作</li>
<li><code>Ctrl + r</code> 重做（Redo），即撤销的撤销。</li>
</ul>
<h2 id="删除命令">删除命令</h2><ul>
<li><code>dl</code> 删除当前字符， <code>dl</code>=<code>x</code></li>
<li><code>dh</code> 删除前一个字符</li>
<li><code>dd</code> 删除当前行</li>
<li><code>dj</code> 删除上一行</li>
<li><code>dk</code> 删除下一行</li>
<li><code>10d</code> 删除当前行开始的10行。</li>
<li><code>D</code> 删除当前字符至行尾。<code>D</code>=<code>d$</code></li>
<li><code>d$</code> 删除当前字符之后的所有字符（本行）</li>
<li><code>kdgg</code> 删除当前行之前所有行（不包括当前行）</li>
<li><code>jdG</code>（jd shift + g）   删除当前行之后所有行（不包括当前行）</li>
<li><code>:1,10d</code> 删除1-10行</li>
<li><code>:11,$d</code> 删除11行及以后所有的行</li>
<li><code>:1,$d</code> 删除所有行</li>
</ul>
<h2 id="复制和粘贴">复制和粘贴</h2><ul>
<li><code>yy</code> 拷贝当前行</li>
<li><code>nyy</code> 拷贝当前后开始的n行，比如2yy拷贝当前行及其下一行。</li>
<li><code>p</code> 在当前光标后粘贴,如果之前使用了yy命令来复制一行，那么就在当前行的下一行粘贴。</li>
<li><code>shift+p</code> 在当前行前粘贴</li>
<li><code>:1,10 co 20</code> 将1-10行插入到第20行之后。</li>
<li><code>:1,$ co $</code> 将整个文件复制一份并添加到文件尾部。</li>
<li><strong>正常模式下按<code>v</code>（逐字）或<code>V</code>（逐行）进入可视模式，然后用<code>jklh</code>命令移动即可选择某些行或字符，再按<code>y</code>即可复制</strong></li>
<li><code>ddp</code> 交换当前行和其下一行</li>
<li><code>xp</code> 交换当前字符和其后一个字符</li>
</ul>
<h2 id="剪切命令">剪切命令</h2><ul>
<li><strong>正常模式下按<code>v</code>（逐字）或<code>V</code>（逐行）进入可视模式，然后用<code>jklh</code>命令移动即可选择某些行或字符，再按d即可剪切</strong></li>
<li><code>ndd</code> 剪切当前行之后的n行。利用p命令可以对剪切的内容进行粘贴</li>
<li><code>:1,10d</code> 将1-10行剪切。利用p命令可将剪切后的内容进行粘贴。</li>
<li><code>:1, 10 m 20</code> 将第1-10行移动到第20行之后。</li>
</ul>
{% endraw %}
