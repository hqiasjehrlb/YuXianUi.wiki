[Home](https://yuxianui.herokuapp.com)
## 使用說明
#### [安裝](#安裝-1)
#### [設定](#設定-1)
* [開啟設定介面](#遊戲中按下鍵盤esc---介面---插件---yuxianui)
* [選擇喊話事件類型](#選擇喊話事件類型)
* [選擇喊話技能](#選擇喊話技能)
* [增加觸發喊話的技能](#增加觸發喊話的技能)
* [編輯技能喊話](#編輯技能喊話)
### 安裝
* 將下載的YuXianUi.zip解壓縮後的YuXianUi資料夾放入AddOns底下

  (預設路徑: `C:\Program Files (x86)\World of Warcraft\_retail_\Interface\AddOns`)

* 進入遊戲選角畫面或遊戲中開啟插件
### 設定
* #### 遊戲中按下鍵盤ESC -> 介面 -> 插件 -> YuXianUi

  [<img src="https://yuxianui.herokuapp.com/s/img/screenshot/setting_init.jpg" alt="ESC -> 介面 -> 插件 -> YuXianUi" width="80%" />](https://yuxianui.herokuapp.com/s/img/screenshot/setting_init.jpg)

* #### 選擇喊話事件類型

  [<img src="https://yuxianui.herokuapp.com/s/img/screenshot/select_type.jpg" alt="選擇喊話事件類型" width="80%" />](https://yuxianui.herokuapp.com/s/img/screenshot/select_type.jpg)
    * 斷法技能: 斷法成功時觸發喊話
    * 開始施法: 法術施放送出事件觸發開始喊話

      這個比較特殊, 比方說我把武僧的`嘲心嘯`放在開始施法喊話, 只要嘲心嘯不在CD中, 我對我自己按嘲心嘯(法術施放失敗)也會觸發喊話, 但不是所有的技能都適用這個規則
    * 施法/引導: 引導法術時喊話, 引導中斷, 沒喊完的喊話也會中斷
    * 法術施放成功: 法術施放成功時觸發, 須注意部分引導法術可能會在開始引導時觸發這個事件, 比方說武僧的`狂拳連打`, 並不是在引導結束後才觸發法術成功

* #### 選擇喊話技能

  [<img src="https://yuxianui.herokuapp.com/s/img/screenshot/select_skill.jpg" alt="選擇喊話技能" width="80%" />](https://yuxianui.herokuapp.com/s/img/screenshot/select_skill.jpg)

* #### 增加觸發喊話的技能

  [<img src="https://yuxianui.herokuapp.com/s/img/screenshot/add_skill.jpg" alt="增加觸發喊話的技能" width="80%" />](https://yuxianui.herokuapp.com/s/img/screenshot/add_skill.jpg)
    * 可以輸入技能名稱, 透過下方的`查ID`來查詢技能的ID
    * 可以直接加入技能名稱或技能ID來觸發技能喊話

      用技能名稱有個好處, 比方說武僧的`石形絕釀`在坦天賦跟補天賦是不同的技能ID, 以技能名稱觸發喊話就不用設定兩個ID

* #### 編輯技能喊話

  [<img src="https://yuxianui.herokuapp.com/s/img/screenshot/edit_talk.jpg" alt="編輯技能喊話" width="80%" />](https://yuxianui.herokuapp.com/s/img/screenshot/edit_talk.jpg)
    * 先由`選擇要編輯的喊話`右方的`+`, `-`按鈕增加/刪除


  [<img src="https://yuxianui.herokuapp.com/s/img/screenshot/select_talk.jpg" alt="選擇要編輯的喊話" width="80%" />](https://yuxianui.herokuapp.com/s/img/screenshot/select_talk.jpg)
    * 選擇要編輯的喊話
    * 等待__秒是這句台詞喊完後, 假如還有下一句台詞, 要等待幾秒才會喊下一句台詞
    * 右方的選擇喊話頻道, 可以選擇
        * 自動: 自動判斷喊話頻道優先順序, 副本頻道 -> 團隊警告 -> 團隊 -> 小隊 -> 大喊
        * 表情/e: 就是 `/e 挖了挖鼻孔` 的用法
        * 大喊: 就是 `/y 你好啊` 的用法


  [<img src="https://yuxianui.herokuapp.com/s/img/screenshot/random_talk.jpg" alt="隨機喊話" width="80%" />](https://yuxianui.herokuapp.com/s/img/screenshot/random_talk.jpg)
    * 右方的check box可以勾選是否隨機喊話, 若勾選, 則從此技能所有的台詞中, 隨機挑一句出來喊
    * 確定編輯完成後按儲存, 儲存當前選擇的台詞