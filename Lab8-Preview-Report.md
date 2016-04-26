# Lab8 Preview Report 
### Topic
* **Linux device driver**  
* **GPIO and I2C**  
  
### Introduce Linux device driver
* **Introduction**  
  Device driver 是介於實體設備與程式間的橋樑，它是屬於 kernel 的一部分，user application 可以透過 driver 來使用實體設備。  
  在 Linux 中所有的 device 都是以檔案的形式存在，每個檔案都有自己特殊的屬性。我們可以在 /dev 中找到目前系統所有的 device ，這些 device 也不一定是實際存在的硬體，也有可能是以虛擬的方式掛載上去的，如：硬碟分割區。  
  
  而關於設計一個 Linux 的 device driver ，必須先知道 Linux 的 device driver 使用上的架構，大致架構如下  
 1. application 透過 system call 介面和 kernel 溝通  
 2. 透過 kernel 的 VFS ( Virtual File System ) 層與 Linux 驅動程式物件溝通  
  
 Device driver 主要可以分成 2 個層面討論，即為 Virtual device driver 和 Physical device driver 。 Virtual device driver 指的是往上層(軟體)支援 Linux kernel 所提供的 Virtual File System 層，藉此實作 system calls。使用者可透過 system call interface 和 device driver 溝通。 Physical device driver 指的是往下層(硬體)使用 Linux kernel 所提供的 device interface 來存取並控制實體硬體裝置。  
  設計者在設計好的硬體控制的同時，也要顧慮好如何善用 Linux 所提供的 interface ，並配合 user application 來設計應用程式。與 user application 如何互動，也是撰寫驅動程式時不能忽略的一個重要要素。  
  
  Driver 設計好之後，可以透過1.寫成 module 掛載至 kernel ，好處是可以在不重開機的情況下，動態載入/卸載 module 即可使用。在開發 driver 時是一個方便的選擇。2.將 driver 直接寫成 kernel 的一部份。可以讓 driver 在開機時就直接掛載到 Linux 上使用。  
  只要將 drvier 包含進 kernel 之後，便可以使用我們設計的 driver 的目標裝置，使用 driver 執行了！
  
* **Related parts of our lab**  
  這次 lab 我們使用上面講的第一種方法來使用新的 driver 。一開始先從網路下載 driver code ，接著用`$ make`編譯之後，得到的  scull.ko 就是我們要使用的 driver module ，接著用`$ sudo insmod scull.ko`將 module 載入使用。接下來就要測試 driver ，先`$ sudo mknod /dev/scull0 c 250 0`手動創造一個上面說的代表裝置的檔案，確定檔案沒有問題之後，一邊改變 scull module ，一邊用 cat 和 more 檢視我們改變的內容，先熟悉`>`和`>>`的使用。第二次才在 code 內加入`printk`指令，並一樣用`>`在 scull 中寫入訊息，此時就會出現我們寫的`printk`指令的內容，如此測試完成就結束。  
  
* **Questions about the topic or our lab**  
  沒有問題  
  
### Introduce GPIO and I2C
* **Introduction**  
    **GPIO** 即 General Purpose I/O 的縮寫。而實際上 GPIOs 就是可以用程式控制其為輸入或輸出 0 或 1 的 digital pins 。GPIO 依現實考量可作為通用輸入（GPI）或通用輸出（GPO）或通用輸入與輸出（GPIO），如當clk generator, chip select等，也可以接上一些簡單的裝置做測試訊號用途，如 LED 。  
  其他實際使用例子還有， Realtek ALC260 chips (audio codec) ，其上有 8 個 GPIO pins ， 原始設計上並沒有要使用到它，因此一些 system integrators (Acer Inc. laptops) 就用在 ALC260 上的第一個 GPIO ( GPIO0 )來開啟電腦內給電腦內建 speaker 或是外接耳機 jack 頭的 amplifier。  
  
  **I2C** 即 Inter-Integrated Circuit 的縮寫，是內部整合電路的稱呼，是一種串列通訊匯流排，由Philips公司在1980年代為了讓主機板、手機及嵌入式系統用以連接低速周邊裝置而發展，主要應用在board-to-board。常見的I2C匯流排依傳輸速率的不同分訂不同的模式：有標準模式（100 Kbit/s）、低速模式（10 Kbit/s），並且時脈頻率可被允許下降至零，即代表可以暫停通訊。  
  I2C 串列傳輸包括四個部分：起始信號、設備位址發送、數據傳送和停止信號。I2C 中的 device 有分 Mater 和 Slave 兩類。  
  Master 定義： the device which initiates a transfer, generates clock signals and terminates a transfer  
  Slave 定義： the device addressed by a master  
  由 Master 發送起始信號來開起通訊，所有的 slave device 接收到起始信號後會進入接收數據模式。接著 Master 需要發送通訊目標設備的 address 及 R/W 資訊，如此便可以開始進行資料傳輸。  

* **Related parts of our lab**  
  本次實驗要實際使用 Nitrogen6X 的 GPIO pins ，藉以熟悉 pin 腳編號和使用方法。  
  
* **Questions about the topic or our lab**  
  沒有問題
  