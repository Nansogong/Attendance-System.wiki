격일 미팅
===

Logistics
----
- date: 10.May.2017
- time: 16:30 ~ 18:30
- facilitator: 한진수
- attendees: 남현실, 서민규, 신수용, 이재승, 한진수
- Please Bring/Read: -
- Meeting Purpose: 이슈를 공유하고 정하는 시간

Agenda
---
| item | Agenda Item | Time | Presenter|
| --- | ---- |--- |---|
|1| 프론트엔드 진행사항 이야기 | 20 mins| Everyone |
|2| 백엔드 진행사항 이야기 | 20 mins| Everyone |
|3| 이슈 정하기 | 60 mins| Everyone |
|4| 회의 정하기 | 20 mins| Everyone |


Decisions
---
| Decision Made | Impact | Action Required |
| --- | --- | ---|
|다음 회의는 12.May.2017| - | - |
| 회원탈퇴, TA 페이지 뷰, 교수->교수 권한 부여 기능은 Scope에 벗어나는 내용이다. 따라서 나중에 이야기하는 것으로한다. | - | - |
| Profile URL은 합치는 것으로 한다. | - | - |
| Restful로 URL 디자인한다. | - | - |
| DB는 lecture_name추가, phone_num 삭제 student_lecture에서 승인 체크 여부 필드 생성해야한다. | - | open action으로 만들기  |

Open Actions
---
| Action | Who | Due Date | Status or Comment |
| --- | --- | ---| ---- |
|DB 수정 사항 고치기| 한진수 |12.May.2017| [link](https://github.com/Nansogong/Attendance-System/issues/26) |

Closed Actions
---
| Action | Who |  When | Status or Comment |
| ---- | ---- | ---- | ----- |
| 서버 환경 셋팅하기 | 한진수 | 09.May.2017 | [link](https://github.com/Nansogong/Attendance-System/issues/8) 생각보다 늦어짐 |
| 서버 스키마 만들기 | 한진수 | 09.May.2017 | [link](https://github.com/Nansogong/Attendance-System/issues/9) 생각보다 늦어짐 |


### Front-End ###
#### Done ####
- UI 고르기 / 회원가입
- DB 분석
- 부트스트랩 적용 해보기
#### Issue ####
- 부트스트랩 적용하는 법
  - static 생성이였다면 이슈해결, 공부해오기
- 학생과 교수님의 유효함 체크 *하지만 이 방법은 하지 않음*
  - 학생: 아이디는 숫자로구성(학번) 이메일(@한양.ac.kr)로 인증메일 보냄)
  - 교수: 아이디는 자유로움 이메일(@한양.ac.kr)로 인증메일 보냄

### Back-End ###
#### Done ####
- Front Page를 나열해보기
- DB 분석하기
- 팀원과 기능 / 구조 논의
- 이슈 정리하기

#### Issue ####
- 회원 탈퇴 버튼
  - 학번을 잘못 기입한 경우 유니크라서 탈퇴기능이 필요할 거같다.
- TA page는 따로하는지 아니면 학생과 교수페이지에서 혼용해서 만들것인지
- profile은 교수,학생별로 url따로 구성? 
  - status를 가지고 와서 화면만 다르게 뷰 , url은 같게
- 교수님 권한 설정은 어떻게 줄지?
- 관리자페이지 뭐가 필요한지?
- 강의를 어떻게 검색해야 할지?
  - 카테고리별, 검색, 강의 리스트 나열하기
- Rest API를 쓸것인가?
- Excel을 어디까지 뽑아 낼지?

### 정리 ####
- 회원탈퇴, TA 페이지 뷰, 교수->교수 권한 부여, 엑셀 기능은 Scope에 벗어나는 내용이다. 따라서 나중에 이야기하는 것으로한다.
- Profile URL은 합치는 것으로 한다.
- Restful로 URL 디자인한다.
- DB는 lecture_name추가, phone_num 삭제 student_lecture에서 승인 체크 여부 필드 생성해야한다.