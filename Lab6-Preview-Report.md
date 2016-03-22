# Lab6 Preview Report 
### Topic
* **Root file system build tools**  

### Introduce Root file system build tools
* **Introduction**  
  一個完整的 rootfs 一定要有各種建立起作業系統所需要的檔案、程式，這些檔案和程式又各自分散。在面對嵌入式裝置的時候，因為其資源都較有限，故我們不能都用像我們自己電腦一樣大的 rootfs 來支撐嵌入式裝置，因此我們就需要自製一些較精簡的 rootfs ，而要手動建立一個 rootfs ，就需要自己動手組織、建立起 rootfs 所需要大量的檔案和程式，如此顯得極為麻煩複雜且不可靠。  
  
  **Root file system build tools**就是用來快速的自動組織、下載、編譯和安裝這些檔案和程式，並且可以確認其組成的功能是否正常並給予修正，確保組成的 rootfs 是可使用的，且一般的 root file system build tools 本身就已經包含了許多一般 rootfs 需要的封包和資料，並且可以自行擴張需要的資料，不只方便於建立一般需求的 rootfs，客製化自己的 rootfs 也是可行的。  
  有了 Root file sytem build tools ，建立一個 rootfs 才變成一個簡單的過程，因此也才可以輕鬆的修改、重組 rootfs 。甚至只要 rootfs 檔案許可，一個 rootfs 也可以 cross compile 在不同的硬體系統上使用，這些功能使得組建整個 rootfs 的過程方便、快速許多。  
  
  大致介紹幾個 Root file system buld tools：  
  -emDebian ： emDebian 是基於一個簡單的想法來建構 rootfs ，就是從一個成熟的系統中，去除不必要的成分來精簡成所需的系統，其他的 build tools 通常都是從頭開始組建起一個 rootfs ，這一點就和其他的 tools 剛好相反。 emDebian 也提供一些現成的工具使用，如從 deb 檔案提取資料，協助完成系統構建，或是有交叉編譯的功能可以使用，這也造就 emDebian 簡單，多用途的優勢。  
  
  -Buildroot ：由community開發，使用上較簡單，主要用於製作擁有較少資源嵌入式裝置的小型 rootfs ，但是要進階功能的 rootfs 就不推薦這個 tool。雖然不像 emDebian 一樣適合用來製作完整的 rootfs ，但是 emDebian 那樣的組織方法反而就不適合用來做小型 rootfs 。 Buildroot 可以自動生成交叉編譯器、 kernel 、 rootfs 等等，並且生成的軟體也可以交叉編譯至其他硬體系統上，也是製作小型嵌入式裝置很方便的工具。  
  
  
* **Related parts of our lab**  
  這次 lab 是用 Yocto ，一種 rootfs build tool ，用其內建好的封包模式，為我們的板子建立一個新的 rootfs 和 kernel。  
  先下載 git 和 repo ， git 像是一個 source code 的資料庫，是用來控制和管理 source code 的軟體， repo 則是可以協助我們更簡單的使用 git 。從  git 下載 BSP source 後使用 repo 將其整理。接著再下載 bitbake ，設定好 build 環境，就可以開始用 bitbake build 我們要的kernel 和 rootfs ， bitbake 就是用來將一切組建、安裝自動化的工具。而我們使用的這些 git, bitbake 工具，就是 Yocto 的工具，因此這次 lab 我們就是使用 Yocto 在組建我們的 rootfs 。  
  
* **Questions about the topic or our lab**  
  rootfs 的不同會影響到整個裝置支援的功能嗎？就我目前所知是 kernel 才會有這類影響，對於 rootfs 就不是很了解。  
  這次用 Yocto 建立的 rootfs 跟原本的 rootfs 差異在哪裡也不是很清楚。
  
  
