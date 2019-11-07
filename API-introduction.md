* `/login`：登入
* `/logout`：登出

## 主頁面
* `/^$/`：主頁面

## 系統管理員功能
### 使用者管理
* `/user`：使用者列表
* `/user/create`：建立使用者
* `/user/(?P<serial_number>[a-zA-Z0-9]+)`：編輯使用者
* `/user/(?P<serial_number>[a-zA-Z0-9]+)/delete`：刪除使用者
### 單位管理
* `/user/unit_list`：單位列表
* `/user/unit_list/insert`：新增列表
* `/user/unit_list/(?P<department_id>[0-9]+)/edit`：編輯單位
* `/user/unit_list/(?P<department_id>[0-9]+)/delete`：刪除單位
* `/user/unit_list/(?P<squadron_name>[\w]+)/edit`：編輯中隊
* `/user/unit_list/(?P<squadron_name>[\w]+)/delete`：刪除中隊

## 考試管理員功能
### 考試管理
* `/exam`：考試列表
* `/exam/create`：建立考試 
* `/exam/create/(?P<exam_id>[0-9]+)/edit`：編輯考試 
* `/exam/create/(?P<exam_id>[0-9]+)/delete`：刪除考試
### 考卷管理
* `/exam/testpaper`：考卷列表
* `/exam/testpaper/create`：新增考卷
* `/exam/testpaper/(?P<testpaper_name>[%\w\d]+)/edit`：編輯考卷
* `/exam/testpaper/(?P<testpaper_name>[%\w\d]+)/delete`：刪除考卷
* `/exam/testpaper/(?P<testpaper_name>[%\w\d]+)/pick-question/(?P<question_type>[0-9]+)$`：考卷手動選題
* `/exam/testpaper/(?P<testpaper_name>[%\w\d]+)/auto-pick-question/(?P<question_type>[0-9]+)$`：考卷自動選題
### 受測者群組管理
* `/exam/group`：受測者群組列表
* `/exam/group/create`：建立受測者群組
* `/exam/group/(?P<group_name>[%\w\d]+)/edit`：編輯受測者群組
* `/exam/group/(?P<group_name>[%\w\d]+)/delete`：刪除受測者群組
### 考試公告管理
* `/exam/proclamation`：考試公告列表
* `/exam/proclamation/create`：新增公告
* `/exam/proclamation/(?P<proclamation_id>[0-9]+)/detail`：顯示公告
* `/exam/proclamation/(?P<proclamation_id>[0-9]+)/edit`：編輯公告
* `/exam/proclamation/(?P<proclamation_id>[0-9]+)/delete`：刪除公告


## 題庫管理員功能
* `/question`：顯示審核過的題目
* `/question/create`：新增題目
* `/question/review`：審核題目列表
* `/question/review/(?P<question_id>[0-9]+)/enable`：審核題目通過
* `/question/review/(?P<question_id>[0-9]+)/disable`：審核題目未通過

## 題庫操作員功能
* `/question_operator`：顯示尚未審核題目
* `/question_operator/create`：新增題目
* `/question_operator/(?P<question_id>[0-9]+)/edit`：編輯題目
* `/question_operator/(?P<question_id>[0-9]+)/delete`：刪除題目

## NEW
* `/question`: `GET` 題目列表 
  * state: all/passed/rejected/pending/fault, 全部/通過審核/審核不通過/等待審核/被回報錯誤（僅限題目管理員）
  * kind: listening/reading/grammar, 題目型態
* `/question/create`: `GET` 顯示新增題目的頁面; `POST` 新增題目
* `/question/(?P<question_id>[0-9]+)/review`: `POST` 審核題目，是否通過與原因放在 body 中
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
* `/question/(?P<question_id>[0-9]+)/edit`: `GET` 顯示編輯題目的頁面; `POST` 編輯題目
* `/question/(?P<question_id>[0-9]+)`: `DELETE` 刪除題目

## 成績檢閱者功能
* `/score`：成績檢閱列表
* `/score/(?P<exam_id>[0-9]+)$`：該次考試成績檢閱

## 受測者功能
### 檢閱成績
* `/tester`：受測者成績頁面
* `/practice/score`：受測者練習成績
* `/tester/pie`：受測者成績圓餅圖
* `/tester/practice/score`：受測者檢閱成績頁面
### 平時練習
* `/tester/practice/integration`：受測者綜合練習頁面
* `/tester/practice/(?P<practice_type>(listening|reading))`：受測者選擇練習閱讀或是聽力
* `/tester/practice/(?P<practice_id>[0-9]+)/^take/(?P<question_index>[0-9]*)$`：受測者練習頁面
* `` 標註問題
### 模擬鑑測
* `/tester/simulation-exam`：受測者模擬鑑測列表
* `/tester/simulation-exam/(?P<exam_id>[0-9]+)/take/(?P<question_index>[0-9]*)`：受測者進行模擬鑑測

