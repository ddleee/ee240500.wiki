# Lab7 Preview Report 
### Topic
* **Source code debugger**  
* **System emulator (e.g. QEMU)**  
  
### Introduce Source code debugger
* **Introduction**  
  Source code debugger ，如其名，就是我們常用來 debug 的工具。 Source code debugger 讓我們可以清楚的看見我們的程式現在執行到程式碼的哪一步，也可以看到我們的程式 crash 的那一刻和 crash 在程式碼的哪個位置，進而找出錯誤在哪裡並給予修正。我們可以從 debugger 得到許多程式執行的 current state 資訊，如程式執行到的 source code 位置、 register 、 stack frames 、 program memory 、變數或其他可能造成 bug 的因素。  
  而 debugger 又有分幾種類型，有 source-level debugger 、 symbolic debugger 、 low-level debugger 、 machine-language debugger 等，不同種的 debugger 處理的層級也不同。如我們這次使用的 source code debugger 就是屬於 source-level debugger ，使用它來 debug 就可以看到我們 source code 的運行狀況，而 machine-language debugger 看到的則會是 machine language 的運行狀況。都是可以用在不同地方 debug 的良好 debug 工具。  
  
* **Related parts of our lab**  
  這次我們的實驗要用的是一個叫做 gdb 的 source-level debugger 。先在板子的 rootfs 裡裝好 gdb 後，透過執行 helloworld.c ，我們也要先讀過一遍這個程式碼，有大概了解並找到 bug 之後，再用 gdb 執行 helloworld.c ，熟悉一些 gdb 指令並同樣找出 bug 即可。
  
* **Questions about the topic or our lab**  
  沒有問題
  
### Introduce System emulator
* **Introduction**  
  Emulator，通常指的是一種 hardware 或 software 可以讓一個電腦系統( host )表現得像另一個電腦系統。常用來讓 host 端模擬一些在客戶端欲使用的硬體或軟體，就可以達到測試的效果。  
  而 QEMU ( Quick Emulator )就是一種 software 形式的 system emulator。  
  QEMU 是一個免費且 open source 的 system emulator 。較具特色的點就是 QEMU 是用虛擬機的方法來模擬， 透過可以調整的 binary translation 模仿想要模擬的 CPU ，和提供一系列的 device model ，讓它可以很方便的模擬多種未修改的 operating system 。 並且這個虛擬機可以跟 host 端的硬體連接，這些硬體包含硬碟、 CD-ROM drives 、網路卡、 audio interface 和 USB 裝置等，因此 QEMU 也可以完整的使用 host 所擁有的硬體資源做完整的 emulate。 QEMU 還有幾個特色包含有 TCG ( Tiny Code Generator )、 Accelerator ( KVM )還可以 Supported disk image formats ，因為擁有這些特色使得 QEMU 使用起來相當方便。  
  
* **Related parts of our lab**  
  在這次實驗我們也要用 QEMU 在電腦上模擬一個 ARM 的處理器，也就是我們的 Nitrogen6X 的硬體，模擬在執行 helloworld.c 的情形並作 debug 。首先我們先 cross-compile helloword.c to ARM 版本(因為是模擬 ARM 執行)，並丟到`cp hello_arm helloworld.c /var/lib/tftpboot`資料夾，接著就是開啟 QEMU ，用 tftp 下載 hello_arm ，和用電腦開啟另一個 terminal 執行 gdb ，並在連線到在 QEMU 裡開啟的一個 gdb server ，`arm-poky-linux-gnueabi-gdb hello_arm`代表是開啟 ARM 版的 gdb ，如此配合就可以達到模擬遠端 debugger 一個具備 ARM 處理器裝置效果。  
  
* **Questions about the topic or our lab**  
  沒有問題  
  