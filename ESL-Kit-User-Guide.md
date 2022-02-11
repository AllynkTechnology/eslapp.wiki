# 1. 安裝APP



**請下載對應平台的APP**

![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/app_qrcode.png)




# 2. 首次啟動APP

**請同意下列操作權限**


![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/app_permission.png)









# 3. 主畫面說明
 
![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/cert_category.png) 

> **使用者帳號資料會出現在此處。若呈現紅色表示無合法使用者帳號**
> 
> **如何開通使用者帳號??**
> * Android平台: 請將你的google帳號名稱寄到[contact@allynk.com](contact@allynk.com), 收到信件後我們將立即為你開通帳號
> * iOS平台: 請將你的Apple ID帳號名稱寄到[contact@allynk.com](contact@allynk.com), 收到信件後我們將立即為你開通帳號

![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/login_category.png) 

> **伺服器登入情況會出現在此處。若呈現紅色表示離線。另外點入可以看到更多內容及操作**

![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/network_category.png) 

> **電子標籤網路數量會出現在此處。另外點入可以看到更多內容及操作**

![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_category.png) 

> **電子標籤設備數量會出現在此處。另外點入可以看到更多內容及操作**

![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/product_category.png) 

> **示範產品數量會出現在此處。另外點入可以看到更多內容及操作**







# 4. 登入伺服器

![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/login_category.png)
> **點進登入子畫面**

![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/login_settings.png)
> **填入下列資訊**
> 1. 後台位址:   **concentrator.symcreate.com**
> 2. 後台連接埠: **8888**
> 3. 套用認證:   **啟用**

![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/login_button.png)
> **按鍵說明**
> * 儲存: 若上述後台有變動，請按下儲存, APP會將設定存下，並且進行登入動作  
> * 登出: 登出目前的使用者
> * 登入: 進行登入動作


![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/login_signin.png)
> **登入動作**
> 當按下儲存或登入時，會開始進行使用者驗證的程序。
> * Android平台: 透過點擊 _Sign in with Google_ 按鍵，來驗證使用者帳戶
> * iOS平台: 透過點擊 _Apple Sign in_ 按鍵，來驗證使用者帳戶

![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/main_signin_ok.png)
> **登入完成**
> 登入完成後，回到上一頁主畫面可以看到兩種使用者資訊
> * 認證 - 使用者帳戶: 目前是透過何種帳戶登入伺服器
> * 登入 - 組織名稱:   目前使用者是隸屬於哪一個組織








# 5. 安裝電子標籤設備

## 5-1. 認識協調器

![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/coordinator_intro.png)
> * 供電方式:            POE / 5v1A的USB電源供應器
> * Sub-G MAC (SMAC):   電子標籤系統所使用的無線網路地址
> * Ethernet MAC (EMAC):電子標籤系統所使用的有線網路(乙太網路)地址

![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/coordinator_led.png)

> | 燈號狀態 | 描述 |
> | --------- | ------------- |
> | 全熄滅 | 電源沒接或是供電異常 |
> | 綠燈亮 | 供電正常，開機中 |
> | 藍燈閃爍 | 開機完畢，與後台伺服器連接中|
> | **_藍燈亮_** | **_與後台伺服器連線建立，可以開始操作_**|
> | 紅燈亮 | 發生錯誤 |

## 5-2. 認識電子標籤


> |  | 未與協調器綁定 | 已與協調器綁定 | 
> | --- | --------- | ------------- |
> | 離線 |![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_standby.png) | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_disconnected.png) |
> | 連線 | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_joinnewpan.png) | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_connected.png) |

**[Note]出貨時電子標籤已經預先與協調器綁定。開箱時會先看到 _Disconnected_ 畫面，待安裝完協調器後，會看到 _Get Connected_ 畫面**






# 6. 操作電子標籤

**使用者檢查協調器燈號為藍燈長亮，電子標籤畫面為連線畫面(請參照 [*認識電子標籤*](https://github.com/AllynkTechnology/eslapp/wiki/ESL-Kit-User-Guide#%E8%AA%8D%E8%AD%98%E9%9B%BB%E5%AD%90%E6%A8%99%E7%B1%A4))時，表示系統已經準備好可以進行操作了**


## 6-1. 進入標籤頁面

![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_category.png)
> **點進標籤子畫面**

![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_main.png)
> * 點選 ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/search_icon.png)可以搜尋特定的電子標籤
> * 點選 ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/show_more.png)可以查看完整電子標籤的信息
>     | 項目 | 說明 |
>     | --------- | ------------- |
>     | 網路編號 | 目前所隸屬的協調器SMAC末六碼 |
>     | 韌體版本 | 韌體的版本編號 |
>     | 綁定 | 是否與目前連結的協調器綁定 |
>     | 產品 | 相關聯的產品編號 |
>     | 解析度 | 電子標籤螢幕解析度 |
>     | 產品組織編號 | 相關聯的產品所隸屬的組織 |
>
>
>
> * 標籤的圖示說明
>     | 項目 | 說明 |
>     | --------- | ------------- |
>     | 前一次操作的結果 | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/status_icon_chinese.png) |
>     | 綁定的狀態 | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/activate_icon_chinese.png) |
>     | 電池電量 | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/battery_icon_chinese.png) |
>     | 前一次操作的動作種類 | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/operation_icon_chinese.png) |



## 6-2. 搜尋標籤
![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_main.png)
> * 標籤頁面中點選 ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/search_icon.png)會出現搜尋輸入框
> * 預設採用文字搜尋，可以輸入電子標籤標號進行尋找
> * 點選 ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/eye_icon.png)會出現圖示搜尋輸入框，轉換成圖示搜尋模式

## 6-3. 挑選標籤
![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_main.png)
> * 標籤頁面中點選 ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/select_icon.png) 選擇欲操作的電子標籤
> * 標籤頁面中點選 ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/sublist_icon.png) 進入下一頁準備操作

## 6-4. 對標籤指定動作
![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_sublist.png)
> **點入等待操作的標籤頁面**
> * 點選 ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_sublist_play.png) 可以對電子標籤執行所指定的動作
> * 點選 ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_sublist_clean.png) 可以將指定的電子標籤移出此清單
> * 點選 ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_sublist_action.png) 可以指定操作的內容
> * 推送範例圖片
>     |動作 | 步驟 | 說明 |
>     | --------- | ------------- | ------------- |
>     | **推送範例圖片** |  |  |
>     | | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_action_image.png) | 選擇推送範例圖片 |
>     | | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_action_image_refresh.png) | 首次操作請更新範例圖片(不須每次更新) |
>     | | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_action_image_item.png) | 選擇其中一張圖片 |
>     | **推送關聯產品圖片** |  |  |
>     | | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_action_product.png) | 選擇推送關聯產品圖片<br>_請注意，此動作需要先建立對應的產品。請參照產品相關說明_ |
>     | **綁定標籤** |  |  |
>     | | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_action_activate.png) | 選擇綁定標籤 |
>     | | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_action_activate_switch.png) | 選擇綁定或不綁定 |
>     | **燈光控制** |  |  |
>     | | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_action_led.png) | 選擇燈光控制 |
>     | | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_action_led_control.png) | 選擇控制的內容，例如開關或閃爍 |
>     | **即時查詢** |  |  |
>     | | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_action_ping.png) | 選擇即時查詢 |
>     | **調整擺放角度** |  |  |
>     | | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_action_rotate.png) | 選擇調整擺放角度 |
>     | | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_action_rotate_control.png) | 選擇擺放的角度 |
>     | **操作確認及刪除** |  |  |
>     | | ![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/esl_action_button.png) | 確認- 操作確認<br>刪除- 清除目前操作<br>取消- 不做任何動作回到上一頁 |







# 7. 建立範例產品

## 7-1. 進入產品頁面

![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/product_category.png)
> **點進產品子畫面**

## 7-2. 增加新產品

![](https://github.com/AllynkTechnology/eslapp/blob/main/wiki_images/product_add.png)
> **點進增加產品子畫面**
>     | 欄位 | 說明 |
>     | --------- | ------------- |
>     | **產品編號** | aaa |
>     | **品名** | aaa |
>     | **描述** | aaa |
>     | **價格** | aaa |
>     | **特價** | aaa |
>     | **二維碼** | aaa |
>     | **版型** | aaa |

