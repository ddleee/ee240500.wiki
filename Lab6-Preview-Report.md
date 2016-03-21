# Lab6 Preview Report 
### Topic
* **Root file system build tools**  

### Introduce Root file system build tools
* **Introduction**  
  一個完整的 rootfs 一定要有各種建立起作業系統所需要的檔案、程式，這些檔案和程式又各自分散在網路各處，因此每次我們要建立 rootfs 時都會需要手動組織、建立起這些檔案就顯得極為麻煩複雜且不可靠。  
  
  **Root file system build tools**就是用來快速、精確的，自動組織、下載、編譯和安裝這些檔案和程式，並且可以確認其組成的功能是否正常並給予修正，確保了 rootfs 的可靠性。一般的 root file system build tools 本身就已經包含了許多一般 rootfs 需要的封包和資料，並且可以自行擴張需要的資料，不只方便於建立 rootfs，甚至是客製化自己需要的 rootfs 。因為有了這些方便性，建立一個 rootfs 才變成一個可以輕易重現的過程，因此也才可以簡單的修改、重組 rootfs ，甚至只要 rootfs 檔案許可，一個 rootfs 也可以 cross compile 在不同的硬體系統上使用，相較於自己手動重新組織一個 rootfs ，有很大的幫助。
  
* **Related parts of our lab**  
   

* **Questions about the topic or our lab**  
  
  
