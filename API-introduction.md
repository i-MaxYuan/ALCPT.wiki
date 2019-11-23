* `/login`：登入 `system_login` 改為 `login`
* `/logout`：登出 `system_logout` 改為 `logout`

## 主頁面
* `/^$/`：主頁面 **`home`**

***

## 系統管理員功能
### 使用者管理
* `/user`：使用者列表 **_完成_** `user_list`
* `/user/create`：建立使用者 **_完成_** `user_create`
* `/user/(?P<serial_number>[a-zA-Z0-9]+)`：編輯使用者 **_完成_** `user_edit`
* `/user/(?P<serial_number>[a-zA-Z0-9]+)/delete`：刪除使用者 **_完成_** `user_delete`
### 單位管理
* `/user/unit_list`：單位列表 **_完成_** `unit_list`
* `/user/unit_list/insert`：新增列表 **_完成_** `unit_create`，將 `/user/unit_list/insert` 改為 `/user/unit_list/create`
* `/user/unit_list/(?P<department_id>[0-9]+)/edit`：編輯單位 **_完成_** `unit_edit`
* `/user/unit_list/(?P<department_id>[0-9]+)/delete`：刪除單位 **_完成_** `unit_delete`
* `/user/unit_list/(?P<squadron_name>[\w]+)/edit`：編輯中隊 **_完成_** `squadron_edit`
* `/user/unit_list/(?P<squadron_name>[\w]+)/delete`：刪除中隊 **_完成_** `squadron_delete`

***

## 考試管理員功能
### 考試管理
* `/exam`：考試列表 **_完成_** `exam_list`
* `/exam/create`：建立考試 **_完成_** `exam_create`
* `/exam/create/(?P<exam_id>[0-9]+)/edit`：編輯考試 **_完成_** `exam_edit`
* `/exam/create/(?P<exam_id>[0-9]+)/delete`：刪除考試 **_完成_** `exam_delete`
### 考卷管理
* `/exam/testpaper`：考卷列表 **_完成_** `testpaper_list`
* `/exam/testpaper/create`：新增考卷 **_完成_** `testpaper_create`
* `/exam/testpaper/(?P<testpaper_name>[%\w\d]+)/edit`：編輯考卷 **_完成_** `testpaper_edit`
* `/exam/testpaper/(?P<testpaper_name>[%\w\d]+)/delete`：刪除考卷 **_完成_** `testpaper_delete`
* `/exam/testpaper/(?P<testpaper_name>[%\w\d]+)/pick-question/(?P<question_type>[0-9]+)$`：考卷手動選題 **_完成_** `testpaper_pick` 改為 `testpaper_pick_question`
* `/exam/testpaper/(?P<testpaper_name>[%\w\d]+)/auto-pick-question/(?P<question_type>[0-9]+)$`：考卷自動選題 **_完成_** `testpaper_auto_pick` 改為 `testpaper_auto_pick_question`
### 受測者群組管理
* `/exam/group`：受測者群組列表 **_完成_** `group_list` 改為 `testee_group_list`
* `/exam/group/create`：建立受測者群組 **_完成_** ` group_create` 改為 `testee_group_create`
* `/exam/group/(?P<group_name>[%\w\d]+)/edit`：編輯受測者群組 **_完成_** `group_edit` 改為 `testee_group_edit`
* `/exam/group/(?P<group_name>[%\w\d]+)/delete`：刪除受測者群組 **_完成_** `group_delete` 改為 `testee_group_delete`
### 考試公告管理
* `/exam/proclamation`：考試公告列表 **_完成_** `proclamation_list`
* `/exam/proclamation/create`：新增公告 **_完成_** `proclamation_create`
* `/exam/proclamation/(?P<proclamation_id>[0-9]+)/detail`：顯示公告 **_完成_** `proclamation_detail`
* `/exam/proclamation/(?P<proclamation_id>[0-9]+)/edit`：編輯公告 **_完成_** `proclamation_edit`
* `/exam/proclamation/(?P<proclamation_id>[0-9]+)/delete`：刪除公告 **_完成_** `proclamation_delete`


***

### 題庫管理員功能 (舊)
* `/question`：顯示審核過的題目
* `/question/create`：新增題目
* `/question/review`：審核題目列表
* `/question/review/(?P<question_id>[0-9]+)/enable`：審核題目通過
* `/question/review/(?P<question_id>[0-9]+)/disable`：審核題目未通過

### 題庫操作員功能 (舊)
* `/question_operator`：顯示尚未審核題目
* `/question_operator/create`：新增題目
* `/question_operator/(?P<question_id>[0-9]+)/edit`：編輯題目
* `/question_operator/(?P<question_id>[0-9]+)/delete`：刪除題目

## 題庫系統 (新) - 使用角色：題庫管理員及題庫操作員 **_尚未開始進行_**
* `/question`: `GET` 所有題目列表
  * filtered by: all/saved/passed/rejected/pending/fault/handled, 全部/暫存/審核通過/審核不通過/等待審核/被回報錯誤/已處理
      * 題庫管理員允許
          * 型態：所有題目型態
          * 狀態：自己新增的題目（狀態為 saved）及其他所有狀態的題目
      * 題庫管理員不可瀏覽其他人新增且狀態為 saved 的題目（不需要）
      * 題庫操作員僅允許自己製作且瀏覽狀態為 saved 及 rejected 的題目
  * kind: listening/reading/grammar, 題目型態
  * search: 全文關鍵字檢索

  * 顯示欄位：
     * 題目編號 id
     * 題目狀態 state
     * 題目型態 kind
     * 題目內容 content
     * 建立人員編號 id
     * 建立時間 time

* `/question/create`: `GET` 顯示新增題目的頁面; `POST` 新增題目內容，新增題目狀態均為 saved
   * 題目狀態為 saved 時，均須記錄操作者 id 及時間，其題目編號均為臨時性流水號

* `/question/submit`：送出題目，題目狀態由 saved 改為 pending
   * 送出 pending 題目時，均須記錄操作者 id 及時間，將題目移入題庫中，並賦予編號

* `/question/(?P<question_id>[0-9]+)/review`: `POST` 審核題目（題庫管理員）
   * 題目內容、狀態修改，均須記錄修改者 id 及時間
   * 題目狀態為 passed，不可刪除，只能改為 fault
   * 題目狀態為 pending，只可以變更為 passed 或 rejected
      * 可直接改變狀態為 passed 或 rejected （退回）
      * 可直接編輯題目，將狀態由 pending 改為 passed （不退回）
   * 題目狀態為 rejected，可以直接刪除
   * 題目狀態為 fault 時，系統不可刪除，可編輯
      * 選擇編輯：系統視編輯後的題目為新增題目，該題狀態直接設定為 passed，原題目不刪除，將其狀態改為 handled
      * 選擇不編輯：管理員可主動改變題目狀態為 handled（放棄該題），或不改變狀態，仍為 fault（管理員欲留待以後處理）
   * 拒絕原因放在 reason 中
```
{
  "pass": true
}
```
```
{
  "pass": false,
  "reason": "文法錯誤"
}
```
* `/question/(?P<question_id>[0-9]+)/edit`: `GET` 顯示編輯題目的頁面; `POST` 編輯題目內容
   * 題庫管理員只可編輯狀態為 pending 或是 saved 的題目
   * 題庫操作員只可編輯狀態為 saved 或是 rejected 的題目

* `/question/(?P<question_id>[0-9]+)`: `DELETE` 刪除題目
   * 管理員及操作員只可刪除狀態為 saved 及 pending 的題目
   
***

## 成績檢閱者功能
* `/score`：所有考試的名稱及平均成績 **_完成_** `all_exam_score_list`
* `/score/pie$`：所有考試成績圓餅圖 **_完成_** `score_pie` 這是什麼東西？為何是所有考試，而不是單一考試
* `/score/(?P<exam_id>[0-9]+)`：顯示該次考試所有人的成績 **_完成_** `show_exam` 改為 `show_given_exam4all`
* 這裡功能不全，應可以檢視單一受測者的成績 (以時間先後、考試別瀏覽)

***

## 受測者功能
### 檢閱成績 **_TerryChi_**
* `/tester`：受測者成績頁面 **_完成_** `tester_exam_score` `tester` 均應為 `testee`
* `/practice/score`：受測者練習成績 **_未完成_** `tester_practice_score` 這是單一成績嗎？
* `/tester/pie`：受測者成績圓餅圖 **_完成_** `tester_score_pie` 這是單一成績嗎？
* 應可瀏覽自己所有的成績，包含練習及鑑測

### 平時練習 **_TerryChi_**
* `/tester/practice/integration`：受測者綜合練習頁面 **_未完成_** testee_practice_all
* `/tester/practice/(?P<practice_type>(listening|reading))`：受測者選擇練習閱讀或是聽力 **_未完成_** testee_practice_selected
* `/tester/practice/(?P<practice_id>[0-9]+)/^take/(?P<question_index>[0-9]*)$`：受測者練習頁面 **_未完成_** testee_practice
* `` 標註問題 testee_mark_fault_question

### 模擬鑑測 **_DianWei_**
* `/tester/simulation-exam`：受測者模擬鑑測列表 **_未完成_** testee_sim_exam_list
* `/tester/simulation-exam/(?P<exam_id>[0-9]+)/take/(?P<question_index>[0-9]*)`：受測者進行模擬鑑測 **_未完成_** testee_sim_exam_take

