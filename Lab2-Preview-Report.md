# Lab2 Preview Report 
### Topics
* **Booting process of an embedded system board**
* **OS kernel and file system**

### Introduce Booting process of an embedded system board
* **Introduction**  
  這次lab我們會使用 kermit, U-Boot 將 embedded Linux boot 至 Nitrogen6X 板子上。  
  
  **第一步**我們下載 kermit , 接著再編輯 .kermrc 檔案, 用以設定 kermit 參數, 再執行一次 kermit `sudo kermit -c`檢查是否成功。  
  接著我們要 install U-Boot 至 Nitrogen6X 。  
  下載 imx_usb_loader.tar.bz2 , 透過 imx_usb_loader.tar.bz2 , 我們可以從 host 端輸入指令至板子上。接著用 gparted 格式化 sd 卡, 格出一個 FAT 區, 再將 u-boot.nitrogen6q 和 6x_upgrade 移入 sd 卡並插回板子上。接著再用 USB OTG 和 RS-232 to USB adapter 連接板子和電腦, 並且再開啟一個 terminal 執行 kermit 可以將板子與電腦連接(透過 RS-232 )。 連接妥當之後, 在電腦端用 imx_usb 對板子執行暫時的 U-Boot 並馬上停止, 如此 U-Boot 便進入板子的快閃記憶體, 並重新 update 板子上的 U-Boot。最後將 USB OTG 拔下, 之後直接使用板子就可以執行 U-Boot。  
  
  **第二步**我們要從板子透過 tftp (一種簡易檔案傳輸協議)下載 kernel 和 Ramdisk rootfs files 至板子上。  
  先輸入`sudo apt-get install -y tftpd-hpa tftp-hpa`下載 tftp , 再編輯 tftp service 參數使每次 Nitrogen6X 開機就會自動連網。最後再將板子和電腦用 RS-232 並開啟 kermit 連接, 此開板子開機就會自動進入 U-Boot 不須再透過 imx_usb , 再接著設定網路成固定 ip ( host 端一致)就完成。  
  
  **第三步**接著我們要再將 kernel 和 rootf file system 放到 sd 卡內, 並重新 boot Nitrogen6X 。
  首先我們將 sd 卡拔下, 並再次執行 gparted , 將內容刪除後, 格式化出一個 16MB fat16 partition 存放 kernel , 其餘空間再格式化一個 ext3 partition 存放 rootf , 再將 kernel 區域設成 lba (邏輯區塊定址)。再接著 copy `~/lab2/uImage`, `~/lab2/imx6q-nitrogen6x.dtb`, 和`~/lab2/6x_bootscript `至kernel資料夾內, 接著卸載 kernel 區, 為了確保接下來用`dd` copy rootfs 時不會影響到此區, 卸載完成後再 copy rootfs 進入 sd 卡後就可以從電腦拔下 sd 卡, 再插回板子上。重新開啟 Nitrogen6X 並 reset 確認板子 boot 成功。  
  
  再來就是以`root`登入 Nitrogen6X , 就可以查看板子 ip , 並用兩種方法檢查板子連線狀態, 一個是用 ping 檢查和電腦連線狀態, 另一個是用telnet 連接 PTT 確認網路連線完成後即完成。
  
* **Related parts of our lab**  
  因為我們日後課程都會再 Nitrogen6X 上操作, 所以這次 boot Nitrogen6X 對於實驗是很重要的一個基礎, 且不僅限於 Nitrogen6X ,此次 lab 用到的各種工具在各種作業系統上都是主流工具, 因此若想要 boot 其他 embedded system , 這次實驗可以作為一個很好的參考。  

* **Questions about the topic or our lab**  
  先用電腦將 U-Boot 開啟至板子的 flash 上, 之後便能獨自利用板子執行 U-Boot 的原理是什麼? 
  每次在設定一個新的 embedded system 的時候, 流程都會和此次實驗一樣嗎?  
  
### Introduce the OS kernel and file system
* **Introduction**  
  **OS kernel** 的意思是「作業系統核心」。 一台電腦在運作時, 其實真正在運作的是各式各樣的「硬體」, 而不是我們在電腦上執行的軟體, 一個作業系統的核心就是**用來「驅動這些硬體」的檔案**, 也就是說核心就只是系統上面的一個檔案而已, 這個檔案包含了驅動主機各項硬體的偵測程式與驅動模組。  
  而也因為現在硬體更新速度太快, kernel 早期在開發時就有一個叫 **kernel module** 的功能, 意思就是將某些硬體的驅動程式與核心本體隔離, 如此一來每當有新的硬體被開發出來時, 我們不需要再拿一個新的核心來支援這個硬體, 只需要在核心新增這個硬體的驅動程式就可以使用硬體。  
  
  **file system**的意思則是「檔案系統格式」, 我們在分隔完 sd 卡磁區後, 對 sd 卡「格式化」成各種檔案系統 FAT, ext3等等, 就是在設定 file system。不同的作業系統需求的檔案系統也不一樣, 而不同檔案系統的運作方式也會不一樣。 Flash (快閃記憶體)常用的是 FAT 。 Linux 則是 ext2 , ext3 。 微軟 Windows2000 以後的作業系統則使用 NTFS 。  
  拿 Linux 的檔案系統來作例子。一般來說較新的作業系統, 其檔案資料除了實際內容, 通常還有很多檔案屬性, 如 Linux 作業系統的檔案權限(rwx)與檔案屬性(擁有者、群組、時間參數等)。檔案系統通常會將這兩部份的資料分別存放在不同的區塊, 權限與屬性放置到 inode 中, 至於實際資料則放置到 data block 區塊中。另外還有一個超級區塊 (superblock) 會記錄整個檔案系統的整體資訊，包括 inode 與 block 的總量、使用量、剩餘量等。檔案資料在儲存時會將 data 除 block 內, 若 data 量較多則會使用多個 blocks , 而使用的 blocks 的號碼就會儲存在 inode 內, 也就是說, 我們只要找到 inode 就可以知道全部資料所在的 blocks 位置, 也就可以一次讀取整個檔案的實際資料！這種資料存取的方法稱為索引式檔案系統( indexed allocation )。 ext2, ext3 也就是使用此種檔案系統。  

* **Related parts of our lab**  
  當在使用到作業系統的時候, kernel 和 file system 都是我們必定也一直在使用的物件, 且其與我們日常生活的電腦使用也息息相關, 只是相較不如其他功能明顯, 其在嵌入式裝置的領域中是基礎且重要的一環, 因此熟悉這些物件對我們來說是必須的。  

* **Questions about the topic or our lab**  
  沒有  
   
***
註1:  
**kermit** 是一種非同步傳輸協定, 通常利用它來作為個人電腦和大型電腦之間的傳輸協定, 且幾乎在各種平台上都有的傳輸協定, 我們可以使用 UNIX 作業系統的 kermit 指令傳送檔案給大型電腦, 或是由大型電腦傳送出檔案, 它是直接透過終端機來傳送檔案, 把要傳送的檔案系統直接送到終端機畫面上, 因此在傳送端起送 kermit 之前, 我們必須要在接收端先開啟 kermit 的接收程式。  
註2:  
**U-Boot** 是Das U-Boot 的簡稱，其含義是Universal Boot Loader。
是一個遵循GPL的自由軟體， 由德國DENX軟體工程中心的Wolfgang Denk所維護，由SourceForge所主導的開放原始碼開機載入程式。  
簡單來說就是一個開機前須執行的一個小程式。 
***