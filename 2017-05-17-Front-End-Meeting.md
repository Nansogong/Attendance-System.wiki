Front-End Meeting
===

Logistics
----
- date: 17.May.2017
- time: 18:00~22:00
- facilitator: -
- attendees: 서민규, 이재승
- Please Bring/Read: -
- Meeting Purpose: 강의등록,강의찾기 UI구상

Agenda
---
| item | Agenda Item | Time | Presenter|
| --- | ---- |--- |---|
| 1 | 강의등록 Page UI 구상 | 90 mins | Everyone |
| 2 | 강의찾기 Page UI 구상 | 90 mins | Everyone |
| 3 | 셀레니움 Test case 공부 | 50 mins | Everyone |
| 4 | 다음 회의 잡기 | 10 mins | Everyone|

Decisions
---
| Decision Made | Impact | Action Required |
| --- | --- | ---|
| 다음 회의는 19.May.2017 | - | - |

Open Actions
---
| Action | Who | Due Date | Status or Comment |
| --- | --- | ---| ---- |
| UI Css 수정하기 | 서민규, 이재승 | 17.May.2017 | |
| Login Page URL Binding | 서민규, 이재승 | 17.May.2017 | |
| Mysql DB연동하기 | 서민규, 이재승 | 17.May.2017 | |
| 프로그램 운영흐름 이해하기 | 서민규, 이재승 | 17.May.2017 | |


Closed Actions
---
| Action | Who |  When | Status or Comment |
| ---- | ---- | ---- | ----- |
| 강의등록 Page UI 구상 | 서민규, 이재승 | 17.May.2017 | |
| 강의찾기 Page UI 구상 | 서민규, 이재승 | 17.May.2017 | |



- Issue
	- MariaDB를 구체적인 사용법에 대해 알아보기와 URL 바인딩에 대해서 알아보기는 추후 미팅에서 다룰 예정이다.
	- 수업시간 러닝타임은 무조건 같다라고 가정해야 하나.
	- 강의시간 등록은 어떻게 처리할 것인가. 보통 일주일에 한번 수업은 교양이 많고 두번 수업은 전공이 많다.
	- 강의등록 한것을 어떻게 DB에 저장하나? 요일별 강의시작시간이 다른데, DB에 그럼 2개의 요소 생성인가?
		* Radius box를 통해 일주일에 몇번 수업하는지 확인받고 그것을 실시간 동기화 처리를 통해 강의시작시간 입력을 늘린다. 실시간 동기화가 안되는 경우 그냥 요일 체크박스로 나열하고 요일마다 다운링크로 처리하는 하드코딩식으로 진행한다.
	- 그렇다면 라디오박스 value에 따라서 객체요소가 더 생성되게 할수 있나?
	- 학생 강의찾기 뷰에서 CSS가 반응형이 아닌거 같다. 어떻게 처리해야 하나?