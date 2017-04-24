Welcome to the PMFrame wiki!

samplecode

### PMFrame.php 関数 ### 

<pre>PMFrameObject result = PMFrame::PF(データ);</pre>
データにはPlayer, Server, Levelが入ります(NullだとServer扱い)  
PMFrameObjectは対応する順にPFPlayer, PFServer, PFLevelです
<table>
<tr><td>PocketMine-Object</td><td>PMFrameObject</td></tr>
<tr><td>Player</td><td>PFPlayer</td></tr>
<tr><td>Server</td><td>PFServer</td></tr>
<tr><td>Level</td><td>PFLevel</td></tr>
</table>


***

  
### PFPlayer.php 関数 ###
<pre>String name = PFPlayer->getName();</pre>
名前を取得できます
  
***
<pre>Player player = PFPlayer->getPlayer();</pre>
プレイヤーオブジェクトを取得できます
  
***
<pre>PFLevel level = PFPlayer->getLevel();</pre>
PFLevelオブジェクトを取得できます
  
<pre>PFPlayer player = PFPlayer->getNearPlayer();</pre>
一番近くにいるプレイヤーのPFPlayerオブジェクトを取得できます
いなかった場合にNullを返します
  
***
<pre>void PFPlayer->sendMessage(msg);</pre>
デフォルト
  
***
  
<pre>void PFPlayer->sendTip(msg);</pre>
デフォルト
  
***
<pre>void PFPlayer->sendPopup(msg);</pre>
デフォルト
  
***
<pre>void PFPlayer->sendDelayedMessage(msg, tick);</pre>
遅れてメッセージを送信します。
tick分遅れます
  
***
### PFServer.php 関数 ###
<pre>PFArray players = PFServer->getOnlinePlayers();</pre>
PFArrayの形式でサーバーのプレイヤーを取得します
  
***
<pre>PFArray levels = PFServer->getLevels();</pre>
PFArrayの形式でサーバーのレベルを取得します
  
***
<pre>void PFServer->registerEvents(listener, plugin = null);</pre>
イベントを登録します
pluginがnullの場合、listenerクラスをプラグインとします
  
***
<pre>void PFServer->scheduleDelayedTask(task, tick);</pre>
ディレイドタスクを組みます。taskには関数またはTaskObjectが入ります
　　
***
<pre>void PFServer->scheduleRepeatingTask(task, tick);</pre>
リピーティングタスクを組みます。taskには関数またはTaskObjectが入ります
　　
***
### PFLevel.php 関数
<pre>PFArray players = PFLevel->getPlayers();</pre>
PFArrayの形式でそのレベルのプレイヤーを取得します
  
***
<pre>void PFLevel->sendMessage(msg);</pre>
レベル内のプレイヤーにmessageを送ります
  
***
<pre>void PFLevel->sendTip(msg);</pre>
レベル内のプレイヤーにTipを送ります
  
***
<pre>void PFLevel->sendPopup(msg);</pre>
レベル内のプレイヤーにPopupを送ります
  
***
### PFArray.php 関数
<pre>void PFArray->each(func(data){})</pre>
foreach的な
dataにはArrayの要素が入ります
  
***
<pre>void PFArray->set(key, val);</pre>
[key => val].OK?
  
***
<pre>mixed val = PFArray->get(key);</pre>
[key => val].OK?なかったらNull

***

とりあえず終わり
