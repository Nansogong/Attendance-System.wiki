Back-End Meeting
===

Logistics
----
- date: 12.May.2017
- time: 11:00~12:00
- facilitator: -
- attendees: 남현실,신수용
- Please Bring/Read: -
- Meeting Purpose: URL 만들기, 변경된 schema 이해

Agenda
---
| item | Agenda Item | Time | Presenter|
| --- | ---- |--- |---|
| 1| 변경된 schema 이해하기 | 10mins | 남현실,신수용 |
| 2| URL 만들기 | 30mins | 남현실,신수용 |
| 3| 각자 flask기본 공부 | 15mins | 남현실,신수용 |
| 4| 다음 회의 날짜 정하기 | 5mins | 남현실,신수용 |



Decisions
---
| Decision Made | Impact | Action Required |
| --- | --- | ---|
| 다음 회의 때 오늘 못한 login, register기능 만들기 | - | flask 공부하기 |
| 다음 회의는 13.May.2017 | - | - |

Open Actions
---
| Action | Who | Due Date | Status or Comment |
| --- | --- | ---| ---- |
| flask 공부| 남현실,신수용 | - |
| login 기능 만들기(Delay) | 남현실,신수용 | 13.May.2017| PairProgramming |
| register 기능 만들기(Delay) | 남현실,신수용 | 13.May.2017| PairProgramming |

Closed Actions
---
| Action | Who |  When | Status or Comment |
| ---- | ---- | ---- | ----- |
| URL 만들기 | 남현실,신수용 | 12.May.2017 | - |
| 변경된 스키마 읽고 이해하기 | 남현실,신수용 | 12.May.2017 | - |


Issues
====
EXCEL로 내보내기 페이지가 어떤식으로 작동이 될 것인가

Opinions
====
로그인 페이지 : /login
							로그인 페이지
/login/get						로그인 확인
/register						가입 페이지
/register/post						가입
/lectures						강의 리스트 페이지
/lectures/create					강의 등록 페이지
/lectures/create/post				        강의 등록
/users/%user_ID%					유저 프로필 페이지
/users/%user_ID%/edit	                		유저 프로필 수정 페이지
/users/%user_ID%/edit/put		         	유저 프로필 수정
/lectures/%lecture_ID%/%user_ID%        		강의 페이지
/lectures/%lecture_ID%/accepts		                학생 승인 페이지
/lectures/%lecture_ID%/accepts/put	                학생 승인
/accept							교수의 교수 승인 페이지
/accept/put						교수의 교수 승인
/admin							관리자 페이지
/admin/accept						관리자의 교수 승인 페이지
/admin/accept/put					관리자의 교수 승인