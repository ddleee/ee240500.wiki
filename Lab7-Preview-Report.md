# Lab7 Preview Report 
### Topic
* **Source code debugger**  
* **System emulator (e.g. QEMU)**  
  
### Introduce Source code debugger
* **Introduction**  
  Source code debugger ，如其名，就是我們常用來 debug 的工具。 Source code debugger 讓我們可以清楚的看見我們的程式現在執行到程式碼的哪一步，也可以看到我們的程式 crash 的那一刻和 crash 在程式碼的哪個位置，進而找出錯誤在哪裡並給予修正。我們可以從 debugger 得到許多程式執行的 current state 資訊，如程式執行到的 source code 位置、 register 、 stack frames 、 program memory 、變數或其他可能造成 bug 的因素。  
  而 debugger 又有分幾種類型，有 source-level debugger 、 symbolic debugger 、 low-level debugger 、 machine-language debugger 等，不同種的 debugger 處理的層級也不同。如我們這次使用的 source code debugger 就是屬於 source-level debugger ，使用它來 debug 就可以看到我們 source code 的運行狀況，而 machine-language debugger 看到的則會是 machine language 的運行狀況。都是可以用在不同地方 debug 的良好 debug 工具。  
  
* **Related parts of our lab**  
  
  
* **Questions about the topic or our lab**  
  
  
### Introduce System emulator
* **Introduction**  
  Emulator，通常指的是一種 hardware 或 software 可以讓一個電腦系統( host )表現得像另一個電腦系統。常用來讓 host 端模擬一些在客戶端欲使用的硬體或軟體，就可以達到測試的效果。  
  而 QEMU ( Quick Emulator )就是一種 software 形式的 system emulator。  
  QEMU 是一個免費且 open source 的 system emulator 。較具特色的點就是 QEMU 是用虛擬機的方法來模擬， 透過可以調整的 binary translation 模仿想要模擬的 CPU ，和提供一系列的 device model ，讓它可以很方便的模擬多種未修改的 operating system 。 並且這個虛擬機可以跟 host 端的硬體連接，這些硬體包含硬碟、 CD-ROM drives 、網路卡、 audio interface 和 USB 裝置等，因此 QEMU 也可以完整的使用 host 所擁有的硬體資源做完整的 emulate。  
QEMU 還有幾個特色包含有 TCG ( Tiny Code Generator )、 Accelerator ( KVM )還可以 Supported disk image formats ，也因為擁有這些特色使得 QEMU 使用起來相當方便。 
  
* **Related parts of our lab**  
  
  
* **Questions about the topic or our lab**  
  
  