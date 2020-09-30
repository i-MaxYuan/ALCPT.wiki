## No status
1. Modify small places into new topics `After Finish the 'Report' system then to do this.`
1. Add a 'Report' system to report the issued question.
1. 自動選題可以重複刷新
1. 手動修改要能列出所有題目
1. 考試或練習可以回去改填過的題目
1. 考試或練習旁邊的題目表當前的題目上色
1. 自動選題可以選擇類別 ex：考過的題目
1. system manager 無法刪除 user
1. 建立 testpaper 時可以用'難易度(difficulty)'篩選題目
1. 網頁icon
1. 半夜不能練習 Reading Practice & Listening Practice
1. Exam Record List 題目 **未答完** 或 **直接超時未作答** start button 不會變成 finished 
1. 本系統題目有，有多少人做過練習，總練習次數，多少人已利用這個系統
1. question edit func fix


## In progress
1. 轉換成無網路版跟有網路版 --`ㄅㄏ`
   > 有網路版的忘記密碼驗證方式 – Email驗證 or 管理者控制 or 安全提示驗證 
   > 無網路版的忘記密碼驗證方式 – 管理者控制 or 安全提示驗證
1. 中英雙語網站 -- `賴小婷`
1. 新增題目及系統測試 --`Tudou`


## Completed 
2020/9/30
1. 修改 exam & practice 計算成績的邏輯 --> `PG`
   > 1. Exam建立，testee未參加考試(未點擊start)，考試時間到 -->成績不會結算(None)--> 未參加考試
   > 1. Exam建立，testee有參加考試(有點擊start)(未答題)(未跳出待時間到) --> 成績結算(有成績)
   > 1. Exam建立，testee有參加考試(有點擊start)(有答題)(未跳出待時間到) --> 成績結算(有成績)
   > 1. Exam建立，testee有參加考試(有點擊start)(有答題)(跳出且時間到) --> 成績結算(有成績)
   
   > 1. Practice建立，testee有參加考試(未達完題) --> 跳轉 testee_exam_list 繼續作答(成績不會結算(None))
   > 1. Practice建立，testee有參加考試(達完題) --> 成績結算(有成績)

2020/9/29
1. model AnswerSheet 新增 is_tested --> 判斷testee是否有參加考試 -- `PG`

2020/9/28
1. 將模板引擎換成jinja2 --`ㄅㄏ`

2020/9/25
1. 新增 Favorite Question 搜尋功能

2020/9/23
1. 新增 Favorite Question 頁面

2020/9/22
1. 題目-我的最愛 --`PG`

2020/9/17
1. answersheet_content 每一題可顯示對錯 icon，並將判斷式移到後端（frontend --> backend）-- `PG`

2020/9/14
1. 練習過的題目(Question)可轉換成難易度 -- `PG`
   > 


1. Exam chart & reading chart & listening chart 分開 -- `PG`
1. 新增預設頭像 --`ㄅㄏ`

2020/9/13
1. 建立考試加新增考卷小按鈕
1. 更多考試分析--View Testee Score 增加團體平均

2020/9/6
1. 新增Score record 頁面 的 Pie chart + Bar chart -- `PG`
   

## What the hack!?
1. Scores can be sorted to display
1. Will the individual repeat creating the test and skip the notification?
1. Automatic announcement or system help announcement after adding