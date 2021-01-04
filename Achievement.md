# ALCPT Achievement

  

Intro
=====

ALCPT 成就系統目的是為了增加本考試系統的趣味性藉此推動學生以搜集成就競賽的方式來達成學習的目的與成效。

  

Definition
==========

  

1.  testee: the user of the system
2.  Achievement: a set of tasks, defined by the designer, for the player to fulfill so to achieve a milestone and track the progress in a system.
3.  Badge: an artifact associated to the completion of an achievement and given to a player after its completion, or, in gaming terms, after ‘unlocking the achievement’.
4.  A Leaderboard is an ordered list of players based on the scores they have obtained in a specific game.

  

Model design
============

  

Achievement
-----------

''' achievement '''

1.  trophy: also represents badge, user could unlock the trophy after 'unlock' the specific achievement.
2.  name: the name of the achievement, user can set it as their designation since the achievement has been unlocked.
3.  key: the hint how to complete the achievement.
4.  description: In brief about the story or reason of the achievement.
5.  category: different category represents different kind of achievement.
6.  point: point will add to the User.experience after the achievement has completed.
7.  level: some achievements can only be accepted at specific or even higher User.level .
8.  completion: the completion of achievement. Like 'how many times' of reading practice you can complete the achievement.

  

UserAchievement
---------------

''' the achievements that user owns which are completed or in progress '''

1.  user: which user owns the achievement (user\_id).
2.  achievement: which achievement the user own (achievement\_id).
3.  progree: the progression of the achievement (progress/completion).
4.  unlock: if the achievement has been unlocked.
5.  registered\_at: when is the achievement being registered.

  

Level
=====

| <br>level<br> | <br>experience<br> |
| ---| --- |
| <br>1<br> | <br>0<br> |
| <br>2<br> | <br>200<br> |
| <br>3<br> | <br>500<br> |
| <br>4<br> | <br>1000<br> |
| <br>5<br> | <br>2000<br> |
| <br>6<br> | <br>4000<br> |
| <br>7<br> | <br>6000<br> |
| <br>8<br> | <br>8000<br> |
| <br>9<br> | <br>10000<br> |
| <br>10<br> | <br>12000<br> |
| <br>11<br> | <br>14000<br> |
| <br>12<br> | <br>18000<br> |
| <br>13<br> | <br>20000<br> |
| <br>14<br> | <br>22000<br> |
| <br>15<br> | <br>24000<br> |
| <br>16<br> | <br>26000<br> |
| <br>17<br> | <br>28000<br> |
| <br>18<br> | <br>30000<br> |
| <br>19<br> | <br>32000<br> |
| <br>20<br> | <br>34000<br> |
| <br>21<br> | <br>36000<br> |
| <br>22<br> | <br>38000<br> |
| <br>23<br> | <br>40000<br> |

  

Category
========

| <br>number<br> | <br>category<br> |
| ---| --- |
| <br>1<br> | <br>模擬測驗<br> |
| <br>3<br> | <br>聽力練習<br> |
| <br>4<br> | <br>閱讀練習<br> |
| <br>5<br> | <br>模擬考0分<br> |
| <br>6<br> | <br>聽力練習0分<br> |
| <br>7<br> | <br>閱讀練習0分<br> |
| <br><br> | <br><br> |

  

Achievements Taxonomy
=====================

  

Quest
-----

''' Quests are awarded for completing significative tasks or when reaching a milestone in the ALCPT online platform '''

  

*   Exam

| <br><br> | <br>name<br> | <br>key<br> | <br>description<br> | <br>category<br> | <br>point<br> | <br>level<br> | <br>completion<br> |
| ---| ---| ---| ---| ---| ---| ---| --- |
| <br>1<br> | <br>鑑測新手<br> | <br>模擬測驗1次<br> | <br>模擬測驗1次<br> | <br>2<br> | <br>50<br> | <br>1<br> | <br>1<br> |
| <br>2<br> | <br>在鑑測的路上<br> | <br>模擬測驗3次<br> | <br>模擬測驗3次<br> | <br>2<br> | <br>200<br> | <br>1<br> | <br>3<br> |
| <br>3<br> | <br>誰說模擬考很困難<br> | <br>模擬測驗5次<br> | <br>模擬測驗5次<br> | <br>2<br> | <br>500<br> | <br>1<br> | <br>5<br> |
| <br>4<br> | <br>模擬考大佬<br> | <br>模擬測驗7次<br> | <br>模擬測驗7次<br> | <br>2<br> | <br>1000<br> | <br>1<br> | <br>7<br> |
| <br>5<br> | <br>黑道老大<br> | <br>模擬測驗9次<br> | <br>模擬測驗9次<br> | <br>2<br> | <br>1500<br> | <br>1<br> | <br>9<br> |
| <br>6<br> | <br>CEO<br> | <br>模擬測驗12次<br> | <br>模擬測驗12次<br> | <br>2<br> | <br>2000<br> | <br>1<br> | <br>12<br> |
| <br>7<br> | <br>薑還是老的辣<br> | <br>模擬測驗15次<br> | <br>模擬測驗15次<br> | <br>2<br> | <br>2500<br> | <br>1<br> | <br>15<br> |

*   Listening practice

| <br><br> | <br>name<br> | <br>key<br> | <br>description<br> | <br>category<br> | <br>point<br> | <br>level<br> | <br>completion<br> |
| ---| ---| ---| ---| ---| ---| ---| --- |
| <br>1<br> | <br>聽力新手登場<br> | <br>聽力練習1次<br> | <br>聽力練習1次<br> | <br>3<br> | <br>50<br> | <br>1<br> | <br>1<br> |
| <br>2<br> | <br>發掘英文聽力之路<br> | <br>聽力練習5次<br> | <br>聽力練習5次<br> | <br>3<br> | <br>100<br> | <br>1<br> | <br>5<br> |
| <br>3<br> | <br>誰說聽力很困難<br> | <br>聽力練習10次<br> | <br>聽力練習10次<br> | <br>3<br> | <br>100<br> | <br>1<br> | <br>10<br> |
| <br>4<br> | <br>聽力真正的開始<br> | <br>聽力練習20次<br> | <br>聽力練習20次<br> | <br>3<br> | <br>200<br> | <br>1<br> | <br>20<br> |
| <br>5<br> | <br>聽力回不去了<br> | <br>聽力練習30次<br> | <br>聽力練習30次<br> | <br>3<br> | <br>200<br> | <br>1<br> | <br>30<br> |
| <br>6<br> | <br>不可能的聽力<br> | <br>聽力練習50次<br> | <br>聽力練習50次<br> | <br>3<br> | <br>500<br> | <br>1<br> | <br>50<br> |
| <br>7<br> | <br>上帝也在聽<br> | <br>聽力練習100次<br> | <br>聽力練習100次<br> | <br>3<br> | <br>1000<br> | <br>1<br> | <br>100<br> |

*   Reading practice

| <br><br> | <br>name<br> | <br>key<br> | <br>description<br> | <br>category<br> | <br>point<br> | <br>level<br> | <br>completion<br> |
| ---| ---| ---| ---| ---| ---| ---| --- |
| <br>1<br> | <br>閱讀新手登場<br> | <br>閱讀練習1次<br> | <br>閱讀練習1次<br> | <br>4<br> | <br>50<br> | <br>1<br> | <br>1<br> |
| <br>2<br> | <br>發掘閱讀英文之路<br> | <br>閱讀練習5次<br> | <br>閱讀練習5次<br> | <br>4<br> | <br>100<br> | <br>1<br> | <br>5<br> |
| <br>3<br> | <br>誰說閱讀英文很困難<br> | <br>閱讀練習10次<br> | <br>閱讀練習10次<br> | <br>4<br> | <br>100<br> | <br>1<br> | <br>10<br> |
| <br>4<br> | <br>閱讀真正的開始<br> | <br>閱讀練習20次<br> | <br>閱讀練習20次<br> | <br>4<br> | <br>200<br> | <br>1<br> | <br>20<br> |
| <br>5<br> | <br>回不去的閱讀<br> | <br>閱讀練習30次<br> | <br>閱讀練習30次<br> | <br>4<br> | <br>200<br> | <br>1<br> | <br>30<br> |
| <br>6<br> | <br>不可能的閱讀<br> | <br>閱讀練習50次<br> | <br>閱讀練習50次<br> | <br>4<br> | <br>500<br> | <br>1<br> | <br>50<br> |
| <br>7<br> | <br>上帝也閱讀<br> | <br>閱讀練習100次<br> | <br>閱讀練習100次<br> | <br>4<br> | <br>1000<br> | <br>1<br> | <br>100<br> |

  

  

Trophies
--------

''' unique achievements that can be acquired just by few players in this ALCPT platform '''

*   leaderboard

  

  

Red Marks
---------

''' assigned to user that performs poorly or commit negative actions in the platform '''

| <br><br> | <br>name<br> | <br>key<br> | <br>description<br> | <br>category<br> | <br>point<br> | <br>level<br> | <br>completion<br> |
| ---| ---| ---| ---| ---| ---| ---| --- |
| <br>1<br> | <br>衝鋒敢死隊<br> | <br>模擬考30分以下1次<br> | <br><br> | <br>5<br> | <br>50<br> | <br>1<br> | <br>1<br> |
| <br>2<br> | <br>靜心大師<br> | <br>模擬考30分以下3次<br> | <br><br> | <br>5<br> | <br>100<br> | <br>1<br> | <br>3<br> |
| <br>3<br> | <br>我能怎麼辦我也很絕望啊<br> | <br>模擬考30分以下5次<br> | <br><br> | <br>5<br> | <br>200<br> | <br>1<br> | <br>5<br><br><br><br> |
| <br>4<br> | <br>真沒意思<br> | <br>聽力練習30分以下1次<br> | <br><br> | <br>6<br> | <br>50<br> | <br>1<br> | <br>1<br> |
| <br>5<br> | <br>我聽不懂<br> | <br>聽力練習30分以下3次<br> | <br><br> | <br>6<br> | <br>100<br> | <br>1<br> | <br>3<br> |
| <br>6<br> | <br>蛋蛋管理員<br> | <br>聽力練習30分以下5次<br> | <br><br> | <br>6<br> | <br>200<br> | <br>1<br> | <br>5<br> |
| <br>7<br> | <br>有什麼好怕的<br> | <br>閱讀練習30分以下1次<br> | <br><br> | <br>7<br> | <br>50<br> | <br>1<br> | <br>1<br> |
| <br>8<br> | <br>出來混，遲早是要還的<br> | <br>閱讀練習30分以下3次<br> | <br><br> | <br>7<br> | <br>100<br> | <br>1<br> | <br>3<br> |
| <br>9<br> | <br>越在乎越珍惜<br> | <br>閱讀練習30分以下5次<br> | <br><br> | <br>7<br> | <br>200<br> | <br>1<br> | <br>5<br> |