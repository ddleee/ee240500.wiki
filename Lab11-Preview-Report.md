# Lab11 Preview Report 
### Topic
* **Short range and low power wireless protocols (e.g., zigbee)**  
* **AT commands**  
  
### Introduce Short range and low power wireless protocols (e.g., zigbee)
* **Introduction**  
  在現代有許多種不同的短距離的無線通訊協議( protocol )存在，有部分協議是為了某種特定功能制定的，但大部都是可以互相通用的無線通訊協議，只是有各自不同的特色所在。以下舉生活中較常使用和本次實驗用到的兩種短距離無線通訊做介紹 - Bluetooth, ZigBee  
![](http://electronicdesign.com/content/content/74547/74547_table-sm.jpg)  
  ***Bluetooth***  
  Bluetooth 常見於各式個人的無線產品，如一般市面上的無線耳機,喇叭,鍵盤,滑鼠,影印機等等都是使用 Bluetooth 。  
  Bluetooth 用的是 IBM band 中的 2.4GHz 的頻率做傳輸，用 frequency-hopping spread spectrum (FHSS)技術做傳輸，再使用Gaussian frequency shift keying (GFSK), differential quadrature phase shift keying (DQPSK), or eight-phase-shift differential phase-shift keying (8DPSK)做 modulation 來傳遞資訊，差別在於 GFSK 的資料傳遞速率為 1 Mbits/s, DQPSK 為 2 Mbits/s, 8DPSK 為 3 Mbits/s 。 SIG ( Bluetooth Special Interest Group ) 訂定 Bluetooth 功率只有三種種類，0 dBm (1 mW), 4 dBm (2.5 mW)和 20 dBm (100 mW)，功率最直接影響的就是 Bluetooth 的使用範圍，也就是在理想環境( clear path )中從 10 m 到 100 m 的使用範圍。  
  ***ZigBee***  
  ZigBee 支援各式不同種類的網路型態，有 point-to-point, tree, star 和 point-to-multipoint 。並且其最主要的特色在於它可以建立一個很大的 mesh network ，可以處理多達 65000 個 nodes 。 ZigBee 常見於家中特定物品自動化的通訊，如自動電燈, 或是家中使用 smart meter 如 automated electric meter 等，有些電視也用 ZigBee 取代紅外線操控。在工業上則常使用於工廠自動化, M2M 和最近的物聯網( IoT )等等應用。  

* **Related parts of our lab**  
  我們這次的 lab 要透過 ZigBee ( XBEE )建立 BB 車和電腦或是 Nitrogen6X 的通訊。用兩種方法設計 XBEE 的測試，2.1 用 X-CTU 軟體，2.2 則使用 kermit 。  
  
* **Questions about the topic or our lab**  
  沒有問題  
  
### Introduce AT commands
* **Introduction**  
  AT command 即為 Hayes command set ，是由 Dennis Hayes 開發的一種特殊的 command language。   
  AT command 利用一連串簡短的 text string ，可以互相組合來達成不同的操作，如 dialing, hanging up, 改變連線參數等。  
  
  AT command 又可以細分成四種種類，如  
  1.basic command set – A capital character followed by a digit. For example, M1.  
  2.extended command set – An "&" (ampersand) and a capital character followed by a digit. This extends the basic command set. For example, &M1. Note that M1 is different from &M1.  
  3.proprietary command set – Usually starting either with a backslash (“\”) or with a percent sign (“%”); these commands vary widely among modem-manufacturers.
  4.register commands – Sr=n where r is the number of the register to be changed, and n is the new value that is assigned.  
  (A register represents a specific physical location in memory.)  

* **Related parts of our lab**  
  在 2.1 和 2.2 中最後要用 AT command 測試 XBEE 的設定結果是否正確。
  
* **Questions about the topic or our lab**  
  沒有問題
  