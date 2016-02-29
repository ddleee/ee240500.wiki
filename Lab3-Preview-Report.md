# Lab3 Preview Report 
### Topics
* **Cross-compiler tool chains**
* **CMake**

### Introduce Cross-compiler tool chains
* **Introduction**  
  整個軟體開發的過程，可以大致分為，寫出軟體源碼，用編譯器將其編輯成為目標文件，然后用連接器將目標文件以及相關函數庫連接到一起，最终生成可執行文件，即可以在 CPU 上運行的程序。  
  而這個過程中使用到的編譯器, 文件庫, 連接器等等，就是所謂的 tool chains 。  
  Cross-compiler tool chains 則是可以產生在除了自己本身運行的平台上的另外的平台的目標文件。  
  ex: 用運行在 Windows7 上的 compiler ，編譯出可以執行在 Android 智慧型手機上的程式碼，即是一個cross compiler。  
  
* **Related parts of our lab**  
  一般電腦的硬體 CPU 多為 x86 ，軟體方面，作業系統也多為一般作業系統， Windows , Linux等，而嵌入式系統硬體則多為特定種類 CPU ，如 ARM , MIPS等等，軟體方面則有的有作業系統，有的沒有作業系統，有作業系統又多為特殊作業系統，如 uCOS , embeded Linux等，相較電腦之下硬體與軟體資源都更有限，因此想要有效率的使用嵌入式裝置，除了要先編譯出可以在此 CPU 上執行的程式碼，也必須針對嵌入式系統有限的硬體軟體資源個別利用，才可以做出一個好的嵌入式系統。因此 Cross-compiler tool chains是很重要的一環。  
 
* **Questions about the topic or our lab**  
  
### Introduce CMake
* **Introduction**  

* **Related parts of our lab**  
  
* **Questions about the topic or our lab**  
   
   