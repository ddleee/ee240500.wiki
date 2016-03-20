##三軸加速計模擬車子行走繪製地圖  
* **Objective**  
  藉由控制三軸加速計的傾斜角度和加速方向，模擬車子的動向並顯示在 HTML5 網頁上。  
  
  這麼做在期末做自走車繪製地圖時，能夠有一個初步模擬移動的功能。在期末再結合自走車和其上的超音波感測障礙物距離，就可以繪製地圖並記錄在網頁上。
  
* **List of software and hardware components**  
  ***Hardware***  
  PC  
  Nitrogen6X  
  Accelerometer     
  
  ***Software***  
  kl25_sensors.c ：讀取 accelerometer 資訊。  
  maps.html ：地圖網頁

* **Schematic or flow diagram of your system**  
  [Flow Diagram](https://drive.google.com/file/d/0BwwnzNwF5AwWNEh5dkZvMVBGcms/view?usp=sharing)  
  PC 架設 NFS 給 Nitrogen6X當作 rootfs。
  再用 Nitrogen6X 做 accelerometer 的伺服器並接受 sensor 資訊，且用 lightppd 架設 HTML5 網頁並將資訊上傳。  
  再回到 PC 用瀏覽器可以觀看 HTML5 網站結果。
  