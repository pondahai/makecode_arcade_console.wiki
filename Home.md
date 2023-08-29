Makecode Arcade Game Console(MAGC)  
![image](https://github.com/pondahai/makecode_arcade_console/assets/7918732/43ae8128-0ce5-47d2-abda-0e90b4f3af5e)
  
這部遊戲可以做到：  
1.遊玩makecode arcade遊戲  
2.micropython  
3.nes emulator  
4.DOOM  
  
這部遊戲機的構成：  
1.Raspberry Pico  
2.ST7735 1.8" 160x128 or ILI9341 2.8" 320x240 TFT  
3.Thumbstick(Convert from analog to 4 digital input)  
4.2 action button, select/start buttons  
5.Buzzer  
6.3xAAA Batterys or Lithium Battery Pack  
  
以下我請Bard撰寫介紹文😄  

好的，以下是對 MAGC 的每一項特點的詳細描述：

**硬體**

* **Raspberry Pi Pico 主控**：Raspberry Pi Pico 是一個低功耗的微控制器，具有強大的性能和功能。它配備了 Arm Cortex-M0+ 處理器、264KB 的 RAM 和 2MB 的閃存。
* **ST7735 1.8 英寸或 ILI9341 2.8 英寸 TFT 顯示屏**：ST7735 和 ILI9341 都是高解析度的 TFT 顯示屏，可提供清晰的圖像。1.8 英寸版本的顯示屏分辨率為 160x128，而 2.8 英寸版本的分辨率為 320x240。
* **拇指桿（類比輸入轉換為 4 個數位輸入）**：拇指桿是一種常用的遊戲控制器，可用於控制角色的移動。MAGC 的拇指桿是類比輸入，這意味著它可以輸入連續的值。為了簡化控制，MAGC 將拇指桿轉換為 4 個數位輸入。這使得拇指桿只能輸入 4 個值：上、下、左和右。
* **2 個動作按鈕、選擇/開始按鈕**：2 個動作按鈕用於執行遊戲中的動作，例如跳躍、攻擊或射擊。選擇/開始按鈕用於選擇遊戲或暫停遊戲。
* **蜂鳴器**：蜂鳴器用於播放聲音效果。
* **3xAAA 電池或鋰電池組**：MAGC 可以使用 3xAAA 電池或鋰電池組供電。

**軟體**

* **Makecode Arcade**：Makecode Arcade 是一個基於瀏覽器的遊戲編程平台，可用於創建各種遊戲。它提供了一個直觀的編程界面，非常適合初學者使用。
* **micropython**：micropython 是一個輕量級的 Python 編程語言，可用於 Raspberry Pi Pico 等微控制器。它提供了一個簡潔的 API，非常適合嵌入式系統開發。
* **NES 模擬器**：NES 模擬器可用於在 MAGC 上玩經典的 NES 遊戲。
* **DOOM**：DOOM 是一款經典的第一人稱射擊遊戲。MAGC 的版本是基於 DOS 版本的 DOOM 移植的。

**優點**

* **開源**：MAGC 的硬體和軟體都是開源的，這意味著任何人都可以修改和改進它。這使 MAGC 成為一個非常靈活的平台，可以用於各種目的。
* **靈活**：MAGC 可以用 Makecode Arcade、micropython、NES 模擬器和 DOOM 等多種遊戲。這使 MAGC 成為一個非常通用的遊戲機。
* **價格實惠**：MAGC 的組件價格相對便宜，可以自己組裝。這使 MAGC 成為一個非常實惠的遊戲機。

**補充**

* **MAGC 的硬體設計非常簡單，這使得它易於組裝和維護。**
* **MAGC 的軟體非常完善，提供了各種功能和遊戲。**
* **MAGC 是一種非常適合初學者和經驗豐富的愛好者使用的遊戲機。**

希望這些描述對您有所幫助。