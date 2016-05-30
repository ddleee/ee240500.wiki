## Gesture-Controlled Car
* **Objective**  
  利用 Nitrogen6X 連接的 webcam 辨認手勢，操控 BB 車做遙控車，BB 上裝有 whisker 用來偵測碰撞次數，模擬駕駛判斷並行進的技術。
  
* **List of software and hardware components**  
  ***Hardware***  
  webcam    
  Boe-Bot  
  Piezo Beep
  XBEE  
  Nitrogen6X
  
  ***Software***  
  Propeller C coding  
  OpenCV

* **Schematic or flow diagram of your system**  
  webcam 偵測手勢 input -> XBEE 通訊給車子做出相應動作，如有 whisker 碰撞則倒車，並使車子回到靜止狀態 -> 碰撞到達特定次數 piezo beep 發聲。
  