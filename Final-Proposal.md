## Security Robot
* **Objective**  
  設定一定路線給車子循環移動，如果發現有人則用 webcam 辨識人臉做出相應反應，如果是辨認不出來的人則拍照並發出聲響告知。  
  
* **List of software and hardware components**  
  ***Hardware***  
  webcam    
  Boe-Bot  
  蜂鳴器
  XBEE  
  Nitrogen6X
  
  ***Software***  
  Propeller C coding  
  OpenCV

* **Schematic or flow diagram of your system**  
  車子來回移動發現人，辨識人臉 -> 與 Nitrogen6X 資料庫做比對 -> 視其辨認結果 BB 做出相應反應  
  