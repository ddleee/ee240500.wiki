# Lab2 Preview Report 
### Topics
* **Booting process of an embedded system board**
* **OS kernel and file system**

### Introduce Booting process of an embedded system board
* **Introduction**  
  這次lab我們會使用 kermit, U-Boot 將 embedded Linux boot 至 Nitrogen6X 板子上。  
  在最一開始我們下載 **kermit (註1)**, 接著再編輯 .kermrc 檔案, 用以設定 kermit 參數, 再執行一次 kermit `sudo kermit -c`檢查是否成功。  
  接著我們要 **install U-Boot (註2)**至 Nitrogen6X 。  
  下載 imx_usb_loader.tar.bz2 , 透過 imx_usb_loader.tar.bz2 , 我們可以從 host 端輸入指令至板子上。接著用 gparted 格式化 sd 卡, 隔出一個 FAT 區, 再將 u-boot.nitrogen6q 和 6x_upgrade 移入 sd 卡並插回板子上。接著再用 USB OTG 和 RS-232 to USB adapter 連接板子和電腦, 並且再開啟一個 terminal 執行 kermit 可以將板子與電腦連接(透過 RS-232 )。 連接妥當之後, 在電腦端用 imx_usb 對板子執行暫時的 U-Boot 並馬上停止, 如此 U-Boot 便進入板子的快閃記憶體, 並重新 update 板子上的 U-Boot。最後將 USB OTG 拔下, 之後直接使用板子就可以執行 U-Boot。  
  再來我們要從板子透過 tftp (一種簡易檔案傳輸協議)下載 kernel 和 Ramdisk rootfs files 至板子上。  
  先輸入`sudo apt-get install -y tftpd-hpa tftp-hpa`下載 tftp , 再編輯 tftp service 參數使每次 Nitrogen6X 開機就會自動連網。最後再將板子和電腦用 RS-232 並開啟 kermit 連接, 此開板子開機就會自動進入 U-Boot 不須再透過 imx_usb , 再接著設定網路成固定 ip ( host 端一致)就完成。  
  
  接著我們要再將 kernel 和 rootf file system 放到 sd 卡內, 並重新 boot Nitrogen6X 。
  首先我們將 sd 卡拔下, 並再次執行 gparted , 將內容刪除後, 隔出一個 16MB fat16 partition 存放 kernel , 其餘空間隔一個 ext3 partition 存放 rootf , 再將 kernel 區域設成 lba (邏輯區塊定址)。再接著 copy `~/lab2/uImage`, `~/lab2/imx6q-nitrogen6x.dtb`, 和`~/lab2/6x_bootscript `至kernel資料夾內, 接著卸載 kernel 區, 為了確保接下來用`dd` copy rootfs 時不會影響到此區, 卸載完成後再 copy rootfs 進入 sd 卡後就可以從電腦拔下 sd 卡, 再插回板子上。重新開啟 Nitrogen6X 並 reset 確認板子 boot 成功。  
  再來就是以`root`登入 Nitrogen6X , 就可以查看板子 ip , 並用兩種方法檢查板子連線狀態, 一個是用 ping 檢查和電腦連線狀態, 另一個是用telnet 連接 PTT 確認網路連線完成後即完成。
  
* **Related parts of our lab**  
  因為我們日後課程都會再 Nitrogen6X 上操作, 所以這次 boot Nitrogen6X 對於實驗是很重要的一個基礎, 且不僅限於 Nitrogen6X ,此次 lab 用到的各種工具在各種 embedded system 上都是主流工具, 因此若想要 boot 其他 embedded system , 這次實驗可以作為一個很好的參考。  

* **Questions about the topic or our lab**  
  FAT區是什麼?  
  每次在設定一個新的 embedded system 的時候, 流程都會和此次實驗一樣嗎?  
  
### Introduce the OS kernel and file system
* **Introduction**  
 
   
* **Related parts of our lab**  
  
* **Questions about the topic or our lab**  
   
***
註1:  
**kermit** 是一種非同步傳輸協定, 通常利用它來作為個人電腦和大型電腦之間的傳輸協定, 且幾乎在各種平台上都有的傳輸協定, 我們可以使用 UNIX 作業系統的 kermit 指令傳送檔案給大型電腦, 或是由大型電腦傳送出檔案, 它是直接透過終端機來傳送檔案, 把要傳送的檔案系統直接送到終端機畫面上, 因此在傳送端起送 kermit 之前, 我們必須要在接收端先開啟 kermit 的接收程式。  
註2:  
**U-Boot** 是Das U-Boot 的簡稱，其含義是Universal Boot Loader。
是一個遵循GPL的自由軟體， 由德國DENX軟體工程中心的Wolfgang Denk所維護，由SourceForge所主導的開放原始碼開機載入程式。  
簡單來說就是一個開機前須執行的一個小程式。 
***