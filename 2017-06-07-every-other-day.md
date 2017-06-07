격일 회의
===

Logistics
----
- date: 07.June.2017
- time: 16:30 ~ 17:20
- facilitator: 한진수
- attendees: 남현실, 서민규, 신수용, 이재승, 한진수
- Please Bring/Read: -
- Meeting Purpose: 각자 한일과 할일 공유

Agenda
---
| item | Agenda Item | Time | Presenter|
| --- | ---- |--- |---|
|1| 각자 할일 공유 |20 mins| Everyone|
|2| 해야 할일과 생각해와야 할 것 |30 mins| 한진수|


Decisions
---
| Decision Made | Impact | Action Required |
| --- | --- | ---|
| 다음 회의는 09.Jone.2017 15:30부터 | - | - |

Open Actions
---
| Action | Who | Due Date | Status or Comment |
| --- | --- | ---| ---- |
| 자신이 그렸던 model draw.io로 그리기 | everyone | 08.June.2017 | api부분은 같이 진행 [link](https://github.com/Nansogong/Attendance-System/issues/81)|
| 각자 프로젝트에 투자한 시간 생각해오기 | everyone | 09.June.2017 | [link](https://github.com/Nansogong/Attendance-System/issues/82) |

Closed Actions
---
| Action | Who |  When | Status or Comment |
| ---- | ---- | ---- | ----- |
| - | - | - | - |

회의내용
---
남현실

한일:
- list를 api로 전달 하던 professor list를 website로 옮기고 수정함
- 요번 학기에 개설된 강의를 보여주는 search_lecture get, 학생이 강의를 신청하는 api apply_lecture post 기능 구현
- 로그인한 교수님의 요번학기에 개설한 강의를 신청한 학생 리스트를 보여주는 accept_student get, 그 학생들을 accept, reject 해주는 accept_student post 기능 구현

issue:
- search_lecture에 접근할 수 있는 권한을 학생과 학생인 TA에게 주어야하는데 TA를 학생 타입으로 바꿔 주는 것은 TBD(현재 scope에 어긋남) -> 우선 학생에게만 줌
- accept_student에서도 접근할 수 있는 권한을 교수와 그 교수님의 TA에게 주어야하는데 TA가 어느 교수님의 TA인지 저장해주는 TA db 없음 -> 우선 교수에게만 줌

이재승

한일:
- lecture 만들때 수업 일수에 따라서 어느요일,언제 시작하는 가에 대한 폼을 한번 만들어줄 것인지 두번 만들어 줄것인지 -> jinja로 뿌려주는 법, jquery 찾아봄
- 함수 스켈레톤을 테스팅하려고 짜논것은 있지만 찾아보는데 시간이걸려 실질적인 결과는 없음
- 교수단으로 너무 크게 잡아서 branch 잘못 짬 -> outdate되있음 
  => 에러 안날정도만 짜서 커밋,머지 ->좀 더 작은 task단으로 branch 짜서 진행 중

issue: 
- jquery을 같이 쓸려면 script를 계속 달아줘야하는데 이걸 처음부터 base.html 을 extends안하고 다 짠다음에 나중에 한꺼번에 병합하자로 진행 중이었음 -> 오버헤드

신수용

한일:
- 코드리뷰
- login단의 login, register버튼에 binding

issue:
- 코드리뷰를 하는데 base.html이 있었던게 다른 코드에도 똑같이 있음 -> 가독성 떨어지고 base.html이 제대로 쓰이지 않음
- register, login binding x, 다른 버튼들도 폼만 만들어짐
- js_test -> 제대로 돌아가는 것 같지 않음
- accept professor 똑같은 페이지로 하기로했는데 두개로 나누어져 만들어져있음
- url이나 form이 back-end와 합의가 된 부분이 잘 안지켜지고 있는 것 같음

서민규

한일:
- branch 마감
- accept professor와 js.html html 버튼 수정해서 js로 받아오고 그거에따라 html수정에 의해test_website에 에러가 생겨 테스트 수정
website.py에서 route를 accept professor로 변경
- accept admin도 이것에 맞춰 json으로 만듦

한진수

한일:
- 코드리뷰

issue:
- 피피티 조금씩 만들기 
- 시간을 얼마나 쏟아보냈는지를 피피티에 써야 한다 -> front-end 커밋 부족
- 결과물이 안나옴
- 내일까지 model 자신이 그렸던 것들 draw.io로 그려오기
- 오늘 부터 ppt열어놓을 것
- 카드 못 채운 부분 채우기
- 일요일날까지 마감
- 자기파트말하기? / 자신의 경험담 얘기
- 회고를 한것 바탕으로 어떻게 프로젝트 꾸밀 것인지, 프로젝트 설계하기
- 30분동안 발표해야하니까 1인당 시간분배도 생각해봐야 -> 프로젝트 설명 빼고 인당 4분 정도는 해야하지 않을까
- 달력에 회의 빠져있는지 확인하고 채워 넣을 것임
- 본인의 기여도에 관한 것 필요
- model의 api부분은 단체 체팅방에서 얘기하면서 진행 해보기
- 금요일 : 
- 회고 했던거 다 모아서 종합 회고 => 종합적인 피피티 흐름이 나올 듯 하다
- 생각해오기 => 얼마나 많이 시간을 투자 했는지 -> 증빙 생각해오기(커밋, 문서, 코드 등등) -> 그래프로 나타낼 것임
- 모여서 작업(2~3시간씩 걸릴 듯, 회고를 한뒤 피피티를 어떻게 만들 것인지 생각)
- 미팅미닛 , 챠터 빠진거 없는지 다시보기
