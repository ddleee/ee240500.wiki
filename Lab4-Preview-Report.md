# Lab4 Preview Report 
### Topics
* **Network file systems ( NFS ) and Remote Procedure Call ( RPC )**  

### Introduce NFS and RPC 
* **Introduction**  
  **Network file systems ( NFS )** 的功能，就是可以透過網路，讓不同的機器、不同的作業系統、可以彼此分享個別的檔案 (share files)。所以，你也可以簡單的將他看做是一個檔案伺服器 (file server) ，這個 NFS 伺服器可以讓你的 PC 來將網路遠端的 NFS 伺服器分享的目錄，掛載到本地端的機器當中，在本地端的機器看起來，那個遠端主機的目錄就好像是自己的一個磁碟分割槽一樣 (partition)，使用上相當便利。  
  
  既然有用到網路，那就勢必要開啟埠口 (port) ，而 NFS 除了自己的服務埠口開在2049，因為檔案系統非常複雜，因此還會隨機開啟其他額外 < 1024 的埠口 (特權埠口，需要 root 才能啟用) 提供各種服務。那我們用戶端如何知道埠口的號碼是多少？ 此時就必須靠著 RPC 協定來輔助了。  
  
  **Remote Procedure Call ( RPC )** 最主要的功能就是在指定每個 NFS 功能所對應的 port number ，並且回報給用戶端，讓用戶端可以連結到正確的埠口上去。而 RPC 的運作方法，則是利用當伺服器在啟動 NFS 時會隨機取用數個埠口，並主動的向 RPC 註冊，因此 RPC 可以知道每個埠口對應的 NFS 功能，然後 RPC 又固定使用一個埠口 port 111 來監聽用戶端的需求並回報用戶端正確的埠口，藉此就可以讓用戶端正確的對上 NFS 的埠口囉。  

  簡單地說，若 NFS 是一個提供檔案伺服器的網路服務，需要使用到多個埠口，那 RPC 在這裡就是一個提供 NFS 開啟的埠口的目錄表的網路服務囉。  

  也因此， NFS 必須要有 RPC 存在時才能成功的提供服務，因此我們稱 NFS 為 RPC server 的一種。其他也有很多這樣的伺服器都是向 RPC 註冊來提供服務，如 NIS ( Network Information Service )，也是 RPC server 的一種。  
  
* **Related parts of our lab**  
  透過 NFS 架設檔案伺服器，對在使用嵌入式裝置上有很大的幫助。如我們可以把嵌入式裝置的 root file system 設在 host 端架設的 NFS 上，如此一來就可以減少我們對嵌入式裝置有限的記憶體使用，對於在加減嵌入式的 rootfs 上也變得更加簡單。  
  我們這次的實驗就是要做 NFS 當嵌入式裝置的 rootfs 的實作！  

* **Questions about the topic or our lab**  
  不了解第一步的操作內容是什麼為了達到什麼樣目的，還有 chown , chgrp 的步驟也不太了解意義所在。  
  
