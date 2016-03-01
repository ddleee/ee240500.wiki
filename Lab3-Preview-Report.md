# Lab3 Preview Report 
### Topics
* **Cross-compiler tool chains**
* **CMake**

### Introduce Cross-compiler tool chains
* **Introduction**  
  整個軟體開發的過程，可以大致分為，寫出軟體源碼，用編譯器將其編譯成為目標檔案，然后用連接器將目標檔案以及相關函數庫連接到一起，最终生成可執行文件，即可以在 CPU 上運行的程序。  
  而這個過程中使用到的編譯器, 文件庫, 連接器等等，就是所謂的 tool chains 。  
  Cross-compiler tool chains 則是可以產生在除了自己本身運行的平台上的另外的平台的目標文件。  
  ex: 用運行在 Windows7 上的 compiler ，編譯出可以執行在 Android 智慧型手機上的程式碼，即是一個cross compiler。  
  
* **Related parts of our lab**  
  一般電腦的硬體 CPU 多為 x86 ，軟體方面，作業系統也多為一般作業系統， Windows , Linux等，而嵌入式系統硬體則多為特定種類 CPU ，如 ARM , MIPS等等，軟體方面則有的有作業系統，有的沒有作業系統，有作業系統又多為特殊作業系統，如 uCOS , embeded Linux等，相較電腦之下硬體與軟體資源都更有限，因此想要有效率的使用嵌入式裝置，除了要先編譯出可以在此 CPU 上執行的程式碼，也必須針對嵌入式系統有限的硬體軟體資源個別利用，才可以做出一個好的嵌入式系統。比起直接使用嵌入式裝置編譯，在執行速度較快、記憶體較大的 workstation 編譯程式碼代替在嵌入式做編譯，也是一個辦法。因此 Cross-compiler tool chains是很重要的一環。  
 
* **Questions about the topic or our lab**  
  tool chain 的生成( build )和運作環境( host )的差別在哪?  

### Introduce CMake
* **Introduction**  
  CMake 為「 cross platform make 」的縮寫，是開放原始碼的跨平台的自動化建置系統。CMake 由 Kitware 開發與維護，來自使用者的貢獻使得 CMake 快速成長。  

  CMake 並不直接建構出最終的軟體，而是依照平台、編譯器產生標準的建構檔（如 Unix Makefile 或 Microsoft Visual Studio 的 projects/workspaces），然後再依一般的建置方式使用。和標準的 GNU 開發工具相比，CMake 的角色比 Make 更高階，比較接近 Autotools，而且支援多種不同的平台與編譯器。  
雖然跨平台是 CMake 的重要特色，但由於 CMake 的簡單與彈性，在單一平台上使用也很便利。  
  

* **Related parts of our lab**  
  因為在嵌入式系統上，與我們電腦的差異還是在不同的平台，因此需要用到跨平台的 make 彙整原本的封包之後，才可以進行 make ，因此我們需要學習使用 cmake 。  
  
* **Questions about the topic or our lab**  
  ext3 image , desk image , rootfs image ... 是什麼東西? image 又是什麼東西? 是圖片嗎?  
  make 跟 cmake 的差異在哪? 對確切為何需要使用 cmake 的流程與原因不是很清楚。 
   