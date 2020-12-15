## No status
1. Modify small places into new topics `After Finish the 'Report' system then to do this.`
1. Add a 'Report' system to report the issued question.
1. 自動選題可以重複刷新
1. 手動修改要能列出所有題目
1. 考試或練習旁邊的題目表當前的題目上色
1. 自動選題可以選擇類別 ex：考過的題目
1. 建立 testpaper 時可以用'難易度(difficulty)'篩選題目
1. 0000~0059不能練習 Reading Practice & Listening Practice
1. 本系統題目有，有多少人做過練習，總練習次數，多少人已利用這個系統
1. question edit func fix
1. 成績趨勢分析
1. 對特定使用者發送通知
1. 系統管理員可以刪除user（考試過的不行
1. 限制個人檔案中，圖片檔案大小上限.檔案格式
1. exam刪除報錯
1. 轉換成無網路版跟有網路版
   > 有網路版的忘記密碼驗證方式 – Email驗證 or 管理者控制 or 安全提示驗證 
   > 無網路版的忘記密碼驗證方式 – 管理者控制 or 安全提示驗證
1. showcase 不自動下載及播放影片


## In progress
1. 在考試加一個時鐘
1. 折疊
1. table
1. 新增題目及系統測試 --`TD`
1. 判斷proclamation是考試還是其他reply --`PG`
1. exam record list 的 pagination
1. student_id已存在重複輸入不會噴錯
1. create_user reg_id有空白鍵等特殊字元會噴錯
1. 成績考核toggle
1. 修正英翻中 --`TD`
1. 頁面pagination problem

## Completed

2020/11/15
* 回報問題通知內可以導入回報頁面

2020/11/14
* 模擬考通知內可以開始考試

2020/11/10

* Model 新增 
    * User 新增 level(等級)，experience(經驗值) 欄位
    * 新增 Achievement(成就)，UserAchievement  
* 系統管理員
    1. 成就系統列表
    1. 新增成就
    
* 受測者
    1. 成就列表
    1. 接取成就
    > * 不同成就會有相對應的成接
    > * 當接取的成就條件「未達成」的話為「未完成的成就」
    > * 當接取的成就條件「已達成」的話就會自動轉為「完成的成就」

2020/11/8
1. ALCPT stable version online
   * database: /home/how/dumps/Dump20201207(stable).sql

2020/11/7
1. 修復 popper.min.js.map error

2020/11/6
1. 考試難易度
   * 以正確率(correct_freq)區分
     --> 修正：正確率不會轉換成難易度
   * 以難易度(difficulty)區分(default)

2020/10/21
1. fix reading question multiple create功能 -- `PG`
1. fix 建立新的exam, exam name 存在過不可建立 -- `PG`
1. 新增 Notification Center 頁面 -- `PG`

2020/10/20
1. sidebar改版 -- `PG`
1. header改版 -- `PG`
1. 新增 Answering頁面無法點擊右鍵或複製題目 -- `PG`

2020/10/19
1. manual pick 限制題數功能fix -- `PG`

2020/10/17
1. About改版 -- `PG`
1. 各個page的css與js歸至獨立file -- `PG`
> testpaper_list.html
> testpaper_list.css
> testpaper_list.js


2020/10/15
1. 修正TBManager+TBOperator可用之function --`PG`
1. 新增 header dropdown 的icon -- `PG`
1. 中文版更新 -- `Lai`


2020/10/14
1. Exam 和 Practice增加表統計表+正確率stack bar --`PG`
>功能說明
> * Exam(當人數超過一個人時
> 成績考核: 你的成績、平均分數、考生人數（有參加考試的人）、名次、PR值
> 答題正確率的 stack bar:  listening 與 reading 

> * Exam(只有一個人時
> 成績考核: 你的成績
> 答題正確率的 stack bar:  listening 與 reading 

> * Reading Practice
> 成績考核: 你的成績
> 答題正確率的 stack bar: reading 

> * Listening Practice
> 成績考核: 你的成績
> 答題正確率的 stack bar: listening


2020/10/12
1. header bar 加上 icon --`PG`

2020/10/11
1. Testpaer edit 頁面題目可以reset重新pick
 
2020/10/10
1. 透過url可轉換不同語言 -- 翻譯中...
   > ex 127.0.0.1/zh/

2020/10/9
1. 更新回答題目的使用體驗 -- `PG`
   > * 可自由選擇要回答的題目（包含已回答過的題目）
   > * 選項改成button能更快速方便的選擇答案
   > * 答完題所有題目後才會顯示Submit提交答案卷

2020/10/2
1. 新增網頁icon --`ㄅㄏ`
1. 轉換模板為離線版 --`ㄅㄏ`
   > 不連網版型也不會跑掉，順帶調整了結構，以後無需再一個一個檔案修改
   > 將相關 css檔 存在 static
1. 新增 viewer --> viewer Testee Score --> exam score detail 成績考核 --`PG`
   > * 平均分數
   > * 考生人數
   > * 未考試人數
   > * 及格人數
   > * 不及格人數
   > * 所有考生的成績分布圖(bar chart)

2020/9/30
1. 修改 exam & practice 計算成績的邏輯 -- `PG`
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
   > [一篇文章搞懂Jinja2 Template Engine 模版引擎](https://segmentfault.com/a/1190000018002480)

2020/9/25
1. 新增 Favorite Question 頁面的 搜尋功能
   > 功能說明
   > 1. testee可以以 關鍵字、題目類型、難易度 搜尋收藏的題目

2020/9/23
1. 新增 Favorite Question 頁面 -- `PG`
   > 功能說明
   > 1. testee可瀏覽加到收藏的題目
   > 1. testee可刪除收藏的題目
1. Score Record 顯示改版
   > 說明
   > * tab分為(模擬考成績、閱讀練習成績、聽力練習成績)
   > * 模擬考成績: 顯示 1. Exam成績 2. Exam考試總成績分佈(Bar Chart) 3. Exam考試合格率分析(Pie Chart)
   > * 閱讀練習成績: 顯示 1. Reading成績 2. Reading練習總成績分佈(Bar Chart) 3. Reading練習合格率分析(Pie Chart)
   > * 聽力練習成績: 顯示 1. Listening成績 2. Listening練習總成績分佈(Bar Chart) 3. Listening練習合格率分析(Pie Chart)

2020/9/22
1. 曾練習過Exam或Practice的題目可以加到收藏 --`PG`
   > 功能說明
   > 1. Score Record --> 點擊某次考試紀錄 --> 可將題目加到收藏 (Question.is_favorite=True)
   > 1. testee可刪除收藏的題目 (Question.is_favorite=false)


2020/9/17
1. answersheet_content 每一題可顯示對錯 icon，並將判斷式移到後端（frontend --> backend）-- `PG`
   > 待編輯...

2020/9/14
1. 練習過的題目(Question)可轉換成難易度 -- `PG`
   > 待編輯...

1. Exam chart & reading chart & listening chart 分開 -- `PG`
1. 新增預設頭像 --`ㄅㄏ`
   > 功能說明
   > 在新增user時有預設頭像

2020/9/13
1. 建立考試加新增考卷小按鈕
1. 更多考試分析--View Testee Score 增加團體平均

2020/9/6
1. 新增 Score record 頁面 的 Pie chart + Bar chart -- `PG`
   

## What the hack!?
1. Scores can be sorted to display
1. Will the individual repeat creating the test and skip the notification?
1. Automatic announcement or system help announcement after adding> > > > 