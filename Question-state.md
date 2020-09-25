題目共有六種**狀態** `state`：<br>
**saved** : 暫存<br>
**passed** : 審核通過<br>
**rejected** : 審核未通過<br>
**pending** : 等待審核<br>
**fault** : 回報錯誤<br>
**handled** : 錯誤，已處理
***

![](https://drive.google.com/drive/u/0/my-drive)

Described as follows:
* **saved**：The state of all new questions are `saved`. When a question is submitted to the TBManager for review, its state changes to `pending`<br><br>
* **pending**：All questions waiting for the TBManager review are `pending`. If approved, the state is changed to `passed`; if not approved, the state is `rejected`. The TBManager can write in the reason, the `rejected` question will be returned to the original creator for modification<br><br>
* **passed**：Questions passed by the TBManager are `passed` and become the official questions in the question bank<br><br>
* **rejected**：The state of the questions that the TBManager fails to pass the review is `rejected`, and the system will return the questions that fail the review to the original creator for modification<br><br>
* **fault**：Questions with a state of `Passed` can be found and reported by the testee in normal practice. The question will not be deleted, but will be marked as `fault`. The TBManager can review and modify it. After the modification is completed, a new question and original question are generated. Changed the state to `handled` to avoid subsequent distress<br><br>
* **handled**：Questions with a state of `fault`, after being modified by TBManager<br><br>