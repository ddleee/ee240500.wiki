##Midterm Proposal##
* **Title**

* **Objective**

* **List of software and hardware components**  
PC ：用來架設 NFS 給 Nitrogen6X 做 rootfs ，和開啟瀏覽器瀏覽 HTML5 網頁。  
Nitrogen6X ：用作 sensor 的伺服器端並接受 sensor 資訊，和用 lightppd 架設 HTML5 網頁。  
Accelerometer ：三軸加速計，可以感測傾斜角度和三軸的加速度資訊。  
  
kl25_sensors.c ：用來讀取 accelerometer 資訊。

* **Schematic or flow diagram of your system**