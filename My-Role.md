# Backend
## 내가 구현한 API 목록
| No. | URI Group | Method | URI | Description |
| --- | --- | --- | --- | --- |
| E-001  | /emails | POST |  | 이메일 인증 요청 |
| E-002  |  | POST | /auth | 이메일 인증코드 검증 |
| A-001  | /accounts | POST |  | 회원가입 |
| A-002 |  | POST | /login | 로그인 |
| A-003  |  | POST | /password | 비밀번호 찾기 |
| A-004  |  | POST | /nickname | 닉네임 중복검사 |
| N-001 | /notices | GET | ?page=&size= | 알림 목록 조회, 안 읽은 알림 개수 |
| N-002 |  | POST | /{notice-seq} | 알림 읽음 표시 토글 |
| R-001 | /reports | POST |  | 신고 생성 |
| T-001 | /todos | GET | ?date= | 투두리스트 + 투두 개수 조회 |
| T-002 |  | POST |  | 투두 추가 |
| T-003 |  | PATCH | /{todo-seq} | 투두 수정 및 완료 토글 |
| T-004 |  | DELETE | /{todo-seq} | 투두 삭제 |
| B-001 | /bookmarks | GET |  | 자유열람실 즐겨찾기 목록 조회 |
| B-002 |  | POST | /{meeting-seq} | 자유열람실 즐겨찾기 등록 |
| B-003 |  | DELETE | /{meeting-seq} | 자유열람실 즐겨찾기 해제 |
| A-001 | /achievements | GET |  | 내 업적목록 조회 |
| A-002 |  | GET | /active | 대표 업적 seq 조회 |
| A-003 |  | PUT | /{achieve-seq} | 대표 업적 설정/해제 |
| D-001 | /diaries | GET | ?date= | 해당 날짜의 하루기록 조회 |
| D-002 |  | POST |  | 해당 날짜의 하루기록 생성 |
| D-003 |  | PATCH | /{diary-seq} | 하루기록 수정 |
| D-004 |  | DELETE | /{diary-seq} | 하루기록 삭제 |

## 결과
- [이메일 인증] 사용자가 이메일 인증을 요청 시, UUID(네트워크 상에서 고유성이 보장되는 id를 만들기 위한 표준 규약)를 사용한 10자리 인증코드가 생성되고 이는 프로젝트용 구글 계정을 통해 전송된다. JavaMailSender를 통해 구현했다.
- [알림] 알림 목록은 JPA Pageable을 이용해 pagination을 적용한다. 알림 전송은 ScheduleController를 설정하여 cron 표현식을 통해 기능 별로 시간을 지정하여 반복 실행되도록 했다.
- [하루기록] 사용자가 업로드한 이미지를 DB에 저장하고 이를 이후에 조회할 수 있도록, 파일을 저장하는 StorageService와 ImageController를 만들었다. StorageServiceImpl에서 UUID와 업로드된 파일명을 결합한 이름으로 파일명을 변경하고 저장한다.


## 배운 점
- Spring Boot

Spring 프레임워크의 Controller가 Django 프레임워크의 urls.py 그리고 views.py 같은 역할로, 특정 url로 요청이 들어왔을 때 어떤 동작들을 할지 적는 부분이었다.
Django 프레임워크, 특히 DRF(Django REST Framework)에서는 DB와 데이터로 통신하는 부분은 models.py의 model → serializers.py에서 구현된 serializer → views.py에서 구현된 함수의 로직을 따라 실행된다. url로 요청이 들어오면 이 과정이 역순으로 진행되는 것으로 이해할 수 있다.

Spring Boot를 활용한 Spring 프레임워크에서는 DB와 관련한 Entity와 그에 대응하는 Repository → 이를 참조하는 Service와 Service를 구현하는 ServiceImpl → 이를 참조하여 거시적인 로직을 구현하는 Controller로 구성된다. 요청과 응답의 형식을 지정해줘야 할 때는 Request 객체와 Response 객체를 구현할 수도 있다.

템플릿(혹은 MVC의 V) 부분은 Frontend에서 별도의 프레임워크로 구성하기 때문에 Model 과 Controller의 흐름을 이해한다면 Django와 유사한 점을 찾을 수 있으므로 이러한 공통점에 기반하여 공부했다.

- Spring JPA

SQL 문을 사용하지 않고 DB를 조작할 수 있다는 장점을 가졌기에 JPA를 도입했다. 확실히 pk를 비롯해 컬럼들로 데이터를 조회하는 기능이 이미 구현되어 있어서 사용하기 편리했다.

그러나, 스케줄 등의 API에서 총 4개의 테이블을 조인해야 하는 등 데이터를 조회하기가 꽤 까다로웠고, JpaRepository에서 지원하지 않는 컬럼으로 조회하려고 하는 등의 경우에는 @Query 를 통해 실제 쿼리문을 작성해야 했다. 그러나 여기에 작성한 쿼리문의 결과와 MySQL Workbench에서 실행한 결과가 다른 경우가 있어서 어려웠다.

- MySQL

지난 프로젝트에서는 Django Framework에서 기본적으로 사용할 수 있는 sqlite3를 이용했고, (시행착오 외에는) 따로 SQL문을 사용할 일이 없었다. 이번 프로젝트에서는 ERD를 설계하고 이를 바탕으로 작성된 DB를 활용하며 MySQL을 처음 이용해 보았다. MySQL은 가장 널리 쓰이는 RDBMS 중 하나라고 한다. 이번에 다뤄본 기능들은 스키마 확인 및 간단한 SQL문 실행, 데이터 추가 및 삭제, 테이블 연결 등이었다. Django에서 간단히 제공되는 sqlite를 이용하려면 CLI 환경만 이용해야 하고 기능이 제한적이어서 아쉬웠는데, 실제로 학습한 SQL문을 GUI 환경을 이용하여 손쉽게 사용해 볼 수 있어서 좋았다.

- Git

처음으로 Git flow를 적용해본 프로젝트였다. 지난 프로젝트에서 막 깃에 대해 배웠을 때 브랜치를 나눠 작업했다가 꼬인 경험이 있어서 기능별로 브랜치를 나누거나 커밋하지도 않았고 아예 적용하지 못했었다. (패인은 '작업하는 파일을 나누지 않았기 때문'이었다.)

이번에는 git에 대한 경험이 있는 전공자 팀원들이 함께여서 더 잘 활용할 수 있었다. 기본적으로 backend와 frontend의 레포지토리를 나누어 작업하여 기능명이 겹치는 일을 방지했다. develop 브랜치를 기준으로 'feat/{기능명}'의 브랜치를 분기하여 해당 브랜치에서 관련 내용을 작업한 후, commit 에 대한 merge request를 요청하여 코드 리뷰를 진행했다. 팀원들의 승인을 받으면 develop 브랜치에 병합했다.

코드 리뷰를 진행하니 스프링 프레임워크를 처음 사용하는 입장에서 아주 유익했다. 기존 경험이 있는 팀원들이 조언을 아끼지 않았기 때문이다.

그리고 다른 사람이 작업하고 있는 파일을 건드리지 않는 게 핵심이라는 걸 깨달았다. ~~(실수를 통해 배우는 것!)~~

- Jira

협업툴로 많이 쓴다는 지라를 처음 사용해보았다. 처음에는 Epic과 Story, Task와 하위 task(sub-task)에 각각 어떤 업무를 배정하면 좋을지 애매하다라는 생각이 가장 컸다. 찾아보니 팀에서 정의하기 나름이었고, 우리는 주로 사용하는 방식을 따라 Epic과 Story는 개발과 직접적으로 연관된 크고/작은 업무, Task는 개발 외의 업무 (예: 발표 등)를 배정하기 위해 사용했다.

팀원들끼리는 주로 Gathertown에 모여 소통했기 때문에 Jira는 오직 일정 관리만을 위해 사용했지만, Jira를 통해 팀원들끼리 소통하고 업무 진척도를 파악할 수 있다는 것도 배웠다.

## 아쉬운 점
- 자바 언어와 스프링 프레임워크를 새로 배워 적용하느라 배포와 서버를 경험하지 못한 게 아쉽다. 다음 프로젝트에서는 배포에도 직접 참여하여 배울 것이다. ٩( ᐛ )و