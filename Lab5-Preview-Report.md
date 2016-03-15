# Lab5 Preview Report 
### Topics
* **Accelerometers**
* **Web framework like ruby on rails, django, etc.**

### Introduce Booting process of an embedded system board
* **Introduction**  
  Accelerometer 就是**加速度感測器**，可以偵測到外界的加速度方向，並轉換成 analog 或 digital 訊號輸出給裝置。  
  
  藉由可以感測加速度的這個功能，我們可以讓我們的裝置更了解其身處的環境狀況，如手機與地面傾斜角度或運動方向；或是在電腦裡裝置 accelerometer ，在感應到電腦掉落時及時將硬碟關機，可以減少資料的損壞；甚至裝在汽車內部，可以感應到撞擊並即時彈出安全氣囊保護駕駛等。  
  
  Accelerometer 的運作原理有很多種，例如有利用 piezoelectric effect ，藉由其微小的晶體結構，在受力產生加速度時，晶體會被擠壓而造成電壓訊號輸出；也有利用測量 capacitance 的改變，藉著放置兩塊薄板，其中間就會有一定的電容值，在受力產生加速度時，擠壓一邊薄板改變電容值，經過計算和一些電路處理，也可以輸出加速度訊號給裝置。  

* **Related parts of our lab**  
  在這個實驗我們就將 Accelerometer 跟 Nitrogen6X 用 USB 連接以傳輸資料，將 Accelerometer sensor 得到的資料輸入進 Nitrogen6X ，並用已經安裝好的軟體，整理並展示這些數據(捕捉數據、數據繪圖兩種)。

* **Questions about the topic or our lab**  
  no
  
  
### Introduce the web framework like ruby on rails, django, etc.
* **Introduction**  
  在1990年 Tim Berners-Lee 發明全球資訊網之後，就開始有了動態網頁的需求，早期最風行的方法是使用 Perl CGI ，會在 Perl 程式中，輸出 HTML 內容，這樣的方式在HTML內容佔多數的情況，顯得十分不容易維護及閱讀。  
  
  而大約在 2000 年左右， PHP 、 ASP 等以樣板( Template )為主的程式語言出現了，同時期搭配著關聯式資料庫如 MySQL 一起流行起來。這種寫法與上述的 Perl CGI 恰巧相反，是在 HTML 樣板中內嵌入程式和 SQL 指令，這種用法非常容易使用。特別像是討論區、部落格、內容管理系統( CMS )、 Wiki 這類系統，重點主要在資料的保存和顯示，牽扯的複雜商業邏輯不多，特別適合這樣的開發方式。程式只是資料庫系統的糖衣介面，不需要MVC架構、不需要頁面與程式邏輯分開、不需要物件導向技術，也可以容易的開發。  
  
  直到近年來隨著 Web 2.0 和雲端風潮帶來越來越多的 Web 應用程式開發需求，網站軟體的規模開始增加，需要加入更多的商業邏輯和功能，這樣的開發方式，導致了整個專案的結構變得十分混雜，不利於團隊合作開發。要接手維護這樣的網站，常常會不知道如何閱讀及修改起，因為所有的商務邏輯與 HTML 混雜在一起，不同人開發就有不同的程式架構，缺乏程式文件是常有的事情，也不容易進行測試。於是我們有了**Web framework**的需求，引入完整的物件導向觀念和技術。而所謂的框架就是**制定好了一套規範和慣例，讓開發者在該架構下來進行開發**。  
  
  很多的 Web 框架都實踐一個叫做 MVC 的軟體架構設計模式，將軟體分成三個部分： Model , View , Controller ，透過這個模式(**註**)，我們可以有系統的組織程式碼，並且分離商業邏輯和使用者介面，讓前端與後端開發者可以獨立作業，也讓程式碼有著一致性的結構。有了程式規範，也就更容易維護開發。  

* **Related parts of our lab**  
  我們這次實驗有利用 Nitrogen6X 和 Ubuntu 用 lighttpd 架設網站，並即時將 sensor 所接收的資訊建立在上面，我想這個網頁應該就有用到 Web Framework 架設。 
* **Questions about the topic or our lab**  
  我們在這次的實驗中用了一個 sensors-RGraph.html 就可以把數據都顯示在我們用 lighttpd 架設的網站中。那架設一個網頁的內容，也是利用類似電腦語言如 C 或者是 C++ 來編寫的嗎？是用什麼語言來寫的？  
  
  lighttpd 本身就是一個用來架設網頁的程式嗎？還是他是程式以外的其他種規範？
   
***
註： MVC 運作模式  
  ![MVC 運作模式](https://ihower.tw/rails4/images/intro-mvc-diagram.jpg)  
  這張圖示中的執行步驟是：  
1. 瀏覽器發出HTTP request請求  
2. 負責處理的Controller操作Model資料  
3. Model存取資料庫  
4. Controller將得到的資料餵給View樣板  
5. 回傳最後的HTML成品給瀏覽器  
***