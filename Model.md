# Model

系統Model簡介
=========

  
  

UserManager
-----------

`class UserManager(BaseUserManager):`

`def create_user(self, reg_id, privilege, password=None)`

  

如果user model內定義了其他字段，那麼就要自定義管理器來擴展BaseUserManager

**`create_user()`** 的原型應該接受username字段，加上其他所有必须的字段作為參數。

`reg_id`作為username字段

`privilege`作為必填字段

  

_文件參考:_

1.  BaseUserManager ([_https://docs.djangoproject.com/zh-hans/3.2/topics/auth/customizing/#django.contrib.auth.models.BaseUserManager_](https://docs.djangoproject.com/zh-hans/3.2/topics/auth/customizing/#django.contrib.auth.models.BaseUserManager)
2.  _相似model官方範例（_[_https://docs.djangoproject.com/zh-hans/3.2/topics/auth/customizing/#a-full-example_](https://docs.djangoproject.com/zh-hans/3.2/topics/auth/customizing/#a-full-example)_）_

  

  

* * *

  

User (使用者)
----------

`class User(AbstractBaseUser)`

*   photo (ImageField): 使用者的照片
*   reg\_id (CharField): 使用者註冊id
*   email (EmailField) : 使用者email
*   email\_is\_verified (BooleanField) : 使用者email是否已驗證
*   name (CharField) : 使用者姓名
*   gender (PositiveSmallIntegerField) : 使用者性別
*   privilege (PositiveSmallIntegerField) : 使用者角色 (初始值為 1 代表受測者)
*   created\_time (DateTimeField) : 使用者建立時間
*   update\_time (DateTimeField) : 使用者資料更新時間
*   identity (PositiveSmallIntegerField) : 使用者身份
*   introduction (TextField) : 使用者簡介
*   level (PositiveSmallIntegerField) : 使用者等級 (初始等級為1等)
*   experience (IntegerField) : 使用者經驗值，達成成就後可增加experience (初始值0)
*   browser (TextField)

  

*   TESTEE\_PRIVILEGE = 1 : 受測者角色權限值為 1
*   IDENTITY\_CHOICES : 1. 訪客，2. 學生，3. 老師

`def has_perm` 已被覆寫 參考（ALCPT/alcpt/templatetags/web\_filters.py）

  

1.  _reg\_id為unique=True參考（_[_https://docs.djangoproject.com/zh-hans/3.2/topics/auth/customizing/#django.contrib.auth.models.CustomUser.USERNAME\_FIELD_](https://docs.djangoproject.com/zh-hans/3.2/topics/auth/customizing/#django.contrib.auth.models.CustomUser.USERNAME_FIELD)_）_

* * *

  

Achievement (成就)
----------------

Achievement model 包含每個成就所有的屬性值  
`class Achievement(models.Model)`

*   trophy (ImageField) : 成就獎盃圖片
*   name (CharField) : 成就名稱
*   key (CharField) : 成就提示
*   description (TextField) : 成就概述
*   category (PositiveSmallIntegerField) : 成就類別
*   point (IntegerField) : 成就可獲得之點數(完成後會加到使用者經驗值)
*   level (IntegerField) : 成就可承接之等級
*   completion (IntegerField)：成就相關完成值

  

* * *

  

UserAchievement (使用者成就)
-----------------------

每個使用者所有的成就

*   user (ForeignKey('User')) : 對應到user的id
*   achievement (ForeignKey('Achievement')) : 對應到Achievement 的 id
*   progress (IntegerField) : 成就完成進度，一個成就在還未完成前會紀錄進度值對應到 completion (progress/completion)
*   unlock (BooleanField) : 成就是否有解鎖
*   registered\_at (DateTimeField) : 這個成就在何時被承接

  

* * *

  

Department (科系)
---------------

*   name (CharField) : 科系全名

  

* * *

  

Squadron (中隊)
-------------

*   name (CharField) : 科系全名

  

* * *

  

Student (學生)
------------

*   stu\_id (CharField) : 學生學號
*   user (OneToOneField("User")) : 每個學生只能對應到一個user
*   department (ForeignKey("Department")) : 每個學生可以對到一個科系，每個科系可以對到多個不同的學生
*   grade (PositiveSmallIntegerField) : 學生年級
*   squadron (ForeignKey("Squadron")) : 每個學生可以對到一個中隊，每個中隊可以對到多個不同的學生

  

* * *

  

TestPaper (試卷)
--------------

*   name (CharField) : 試卷名稱
*   question\_list (ManyToManyField("Question")) : 每個試卷可以對到不同的試題，每個試題可以對到不同的試卷
*   created\_time (DateTimeField) : 試卷建立時間
*   created\_by (ForeignKey("User")) : 試卷建立者
*   is\_testpaper (BooleanField) : 是否為試卷 (0 = False = practice; 1 = True = testpaper)
*   is\_used (BooleanField) : 試卷是否已被使用
*   update\_time (DateTimeField) : 試卷更新時間
*   valid (BooleanField) : 試卷是否有效 (無效的試卷無法使用)

  

testpaper\_question\_list
-------------------------

*   testpaper\_id : testpaper的id
*   question\_id : question的id

  

* * *

  

Exam (測驗)
---------

*   name (CharField) : 測驗名稱
*   exam\_type (PositiveSmallIntegerField) : 測驗類別
*   testpaper (ForeignKey("TestPaper")) : 一個測驗可以對到一個試卷，每個試卷可以對到多個測驗（也就是說「一個試卷可以被多個測驗給重複使用」）
*   use\_freq (IntegerField) : 測驗使用頻率
*   modified\_time (DateTimeField) : 測驗修改時間
*   average\_score (FloatField) : 測驗平均分數
*   start\_time (DateTimeField) : 測驗開始時間
*   created\_time (DateTimeField) : 測驗建立時間
*   duration (PositiveSmallIntegerField) : 測驗時間
*   created\_by (ForeignKey("User")) : 測驗建立者，每個測驗可以被一個user建立，每個user可以建立很多個測驗
*   finish\_time (DateTimeField) : 測驗完成時間
*   is\_public (BooleanField) : 測驗是否可以使用
*   testeeList (ManyToManyField('User')) : 測驗者列表，每個測驗可以給多個user考，每個user可以考多個測驗
*   remaining\_time (BigIntegerField) : 測驗剩餘時間
*   is\_started (BooleanField) : 測驗是否開始

  

  

exam\_testeeList
----------------

*   exam\_id: exam的id
*   user\_id: user的id

  

### Exam Type (測驗類別)

Exam = (1, '模擬鑑測')

Practice = (2, '綜合練習')

Listening = (3, '聽力練習')

Reading = (4, '閱讀練習')

  

* * *

  

Question (試題)
-------------

*   q\_type (PositiveSmallIntegerField) : 試題類別
*   q\_file (FileField) : 試題檔案 (聽力檔)
*   q\_content (TextField) : 試題題目 (內容)
*   difficulty (PositiveSmallIntegerField) : 試題難易度
*   issued\_freq (IntegerField) : 試題有問題次數
*   correct\_freq (IntegerField) : 試題正確率
*   q\_time (IntegerField) : 試題被使用次數
*   q\_correct\_time (IntegerField) : 試題正確次數
*   created\_time (DateTimeField) : 試題建立時間
*   update\_time (DateTimeField) : 試題更新時間
*   last\_updated\_by (ForeignKey("User")) : 試題最後更新者，每個試題可以被一個user更新，每個user可以更新多個試題
*   is\_valid (BooleanField) : 試題是否有效 (無效試題無法使用)
*   favorite (ManyToManyField("User")) : 試題user最愛，一個試題可以被多個user加到最愛，每個user可以加多個試題到最愛
*   faulted\_reason (CharField) : 試題被回報錯誤描述
*   state (SmallIntegerField) : 試題狀態 (STATES\_CHOICES2)
*   in_forum (BooleanField) : 試題是否已被討論/出現於討論區頁面
*   best_reply (TextField) : 該討論之最佳解答（未完成
*   replier (OneToOneField("User")) : 該討論之最佳解答之解答者（未完成
  


question\_favorite
------------------

*   question\_id : question的id
*   user\_id : user的id

  

STATES\_CHOICES = (

(1, '審核通過'),

(2, '審核未通過' ),

(3, '等待審核'),

(4, '被回報錯誤'),

(5, '被回報錯誤，已處理'),

(6, '暫存'),

)

  

alcpt/definitions.py

### QusetionType (試題類別)

QA = (1, '聽力／問答', ('Listening/QA'))

ShortConversation = (2, '聽力／簡短對話', ('Listening/Conversation'))

Grammar = (3, '閱讀／文法', ('Reading/Grammar'))

Phrase = (4, '閱讀／名詞片語', ('Reading/Phrase'))

ParagraphUnderstanding = (5, '閱讀／段落理解', ('Reading/paragraph'))

  

* * *

  

Forum (討論區)
-----------

*   f\_question (ForeignKey("Question")) : 討論之試題
*   f\_content (TextField) :討論之留言內容
*   f\_creator (ForeignKey("User")) :該討論之留言者
*   data\_time (DateTimeField) :討論之留言時間

  

* * *

  

Choice (選項)
-----------

*   c\_content (CharField) : 選項內容
*   question (ForeignKey("Question")) :每個選項可以對到一個題目，每個題目可以對到很多個選項
*   is\_answer (BooleanField) : 是否為答案

  

* * *

  

AnswerSheet (答案卷)
-----------------

*   exam (ForeignKey("Exam")) : 每個答案卷可以對到一個測驗，一個測驗可以對到多個答案卷
*   user (ForeignKey("User")) : 每個答案卷可以對到一個user，一個user可以對到多個答案卷
*   finish\_time (DateTimeField) : 答案卷完成時間
*   is\_tested (BooleanField) : 答案卷是否已被填寫
*   is\_finished (BooleanField) : 答案卷是否已結束
*   score (PositiveSmallIntegerField) : 答案卷分

  

* * *

Answer (答案)
-----------

*   answersheet (ForeignKey("AnswerSheet")) : 每個答案可以對到一個答案卷，一個答案卷可以對到多個答案
*   question (ForeignKey("Question")) :每個答案可以對到一個試題，一個試題可以對到多個答案
*   selected (SmallIntegerField) : 答案有沒有被選擇

* * *

  

Group (受測者群組)
-------------

*   name (CharField) : 受測者群組名稱
*   member (ManyToManyField("User")) : 受測者人員，每個受測者群組可以有很多個使用者，每個使用者可以在很多不同的受測者群組
*   created\_by (ForeignKey("User")) : 每個受測者群組可以由一個使用者建立，每個使用者可以建立多個受測者群組
*   update\_time (DateTimeField) : 受測者群組最後更新時間
*   created\_time (DateTimeField) : 受測者群組建立時間

group\_member
-------------

*   group\_id : group的id
*   user\_id : user的id

  

* * *

  

Proclamation (公告)
-----------------

*   title (TextField) : 公告標題
*   text (TextField) : 公告內容
*   is\_read (BooleanField) : 公告是否已讀
*   is\_public (BooleanField) : 公告是否公開
*   recepient (ForeignKey) : 公告接收人，每個公告可以由一個使用者接收，每個使用者接收多個公告
*   exam\_id (PositiveIntegerField) : 測驗id
*   report\_id (PositiveIntegerField) : 問題回報id
*   created\_time (DateTimeField) : 公告建立時間
*   created\_by (ForeignKey) : 公告建立者，每個公告可以由一個使用者發佈，每個使用者發佈多個公告

* * *

  

ReportCategory (回報類別)
---------------------

*   name (CharField) : 回報類別名稱
*   responsibility (PositiveSmallIntegerField) : 回報類別處理權限

* * *

  

Report (問題回報)
-------------

*   user\_notification (BooleanField) : 問題回報使用者通知
*   staff\_notification (BooleanField) : 問題回報管理員通知
*   category (ForeignKey("ReportCategory")) : 問題回報類別，每個問題回報可以有一個回報類別，每個回報類別可以屬於多個問題回報
*   question (ForeignKey("Question")) : 試題，每個問題回報可以有一個試題，每個試題可以被多個問題回報
*   supplement\_note (TextField) : 問題回報內容
*   state (SmallIntegerField) : 問題回報狀態
*   created\_by (ForeignKey("User")) : 問題回報提出者，每個問題回報可以由一個使用者提出，每個使用者可以提出多個問題回報
*   created\_time (DateTimeField) : 問題回報建立時間
*   resolved\_by (ForeignKey("User")) : 問題回報由哪個管理者解決
*   resolved\_time (DateTimeField) : 問題回報解決時間

  

* * *

  

Reply (回覆)
----------

* source (ForeignKey("Report")) : 問題回報之回覆，每個回覆可以屬一個問題回報，每個問題回報可以被多個回覆

* content (TextField) : 回覆內容

* created\_by (ForeignKey("User")) : 回覆者，每個回覆可以由一個使用者建立，每個使用者可以建立多個回覆

* created\_time (DateTimeField) : 回覆時間


* * *


Word Library(單字庫)
----------
* word(TextField) : 英文單字

* translations(TextField) : 中文翻譯


* * *

OnlineStatus(上線狀態)
-----------
* user(OneToOneField("User")) : 一個使用者一個狀態欄位
* online_status(BooleanField) : 上線狀態，上線-True、離線-False


* * *


ScoreRecord(記錄使用者測驗結果)
-----------
* user(ForeignKey("User")) : 一個使用者對應多個紀錄
* exam_type(IntegerField) : 考試類別，1-模擬鑑測、3-聽力練習、4-閱讀練習
* qualified_times(PositiveIntegerField) : 合格次數
* unqualified_times(PositiveIntegerField) : 不合格次數



ExamResult(記錄各模擬測驗結果)
----------
* exam(OneToOneField("Exam")) : 一個模擬測驗對應到一個測驗結果
* range_times(ListField) : 0-100分，每10分一個間距，各間距人數
* testee_num(PositiveIntegerField) : 應測驗人數
* tested(PositiveIntegerField) : 測驗人數
* not_tested_num(PositiveIntegerField) : 未測驗人數
* testee_score(ListField) : 各使用者測驗分數
* testee_grade(ListField) : 各使用者測驗級距(ABCF)
* qualified_num(PositiveIntegerField) : 合格人數
* unqualified_num(PositiveIntegerField) : 不合格人數
