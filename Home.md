Welcome to the PMFrame wiki!

samplecode

### PMFrame.php 関数 ### 
<pre>PMFrameObject result = PMFrame::PF(データ);</pre>
データにはPlayer, Server, Levelが入ります(NullだとServer扱い)  
PMFrameObjectは対応する順にPFPlayer, PFServer, PFLevelです
  
  
### PFPlayer.php 関数 ###
<pre>String name = PFPlayer->getName();</pre>
名前を取得できます
  
<pre>Player player = PFPlayer->getPlayer();</pre>
プレイヤーオブジェクトを取得できます
  
<pre>PFLevel level = PFPlayer->getLevel();</pre>
PFLevelオブジェクトを取得できます
  
<pre>PFPlayer player = PFPlayer->getNearPlayer();</pre>
一番近くにいるプレイヤーのPFPlayerオブジェクトを取得できます
いなかった場合にNullを返します
  
<pre>void PFPlayer->sendMessage(msg);</pre>
デフォルト
  
  
<pre>void PFPlayer->sendTip(msg);</pre>
デフォルト
  
<pre>void PFPlayer->sendPopup(msg);</pre>
デフォルト
  
<pre>void PFPlayer->sendDelayedMessage(msg, tick);</pre>
遅れてメッセージを送信します。
tick分遅れます
  
### PFServer.php 関数 ###
<pre>PFArray players = PFServer->getOnlinePlayers();</pre>
PFArrayの形式でサーバーのプレイヤーを取得します
  
<pre>PFArray levels = PFServer->getLevels();</pre>
PFArrayの形式でサーバーのレベルを取得します
  
<pre>void PFServer->registerEvents(listener, plugin = null);</pre>
イベントを登録します
pluginがnullの場合、listenerクラスをプラグインとします
  
<pre>PFServer->scheduleDelayedTask(func, tick)</pre>
ディレイドタスクを組みます。funcには関数が入ります
　　
<pre>PFServer->scheduleRepeatingTask(func, tick)</pre>
リピーティングタスクを組みます。funcには関数が入ります
　　
...工事中