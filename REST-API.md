| API - No. | URI Group | Method | URI | Description |
| --- | --- | --- | --- | --- |
| E-001  | /emails | POST |  | 이메일 인증 요청 |
| E-002  |  | POST | /auth | 이메일 인증코드 검증 |
| A-001  | /accounts | POST |  | 회원가입 |
| A-002 |  | POST | /login | 로그인 |
| A-003  |  | POST | /password | 비밀번호 찾기 |
| A-004  |  | POST | /nickname | 닉네임 중복검사 |
| U-001  | /users | GET |  | 내 프로필 조회 |
| U-002  |  | GET | /{user-seq} | 타인 프로필 조회 |
| U-003  |  | PATCH |  | 프로필 정보 수정 |
| U-004  |  | PATCH | /password | 비밀번호 수정 |
| U-005  |  | PATCH | /nickname | 닉네임 수정 |
| U-006  |  | GET | /studies?page=&size= | 내가 포함된 스터디 목록 조회 |
| U-006-1 |  | GET | /studies/today | 내가 포함된 스터디 목록 조회 중 오늘거 |
| U-007  |  | GET | /studies/{study-seq} | 내가 포함된 스터디 상세 조회 |
| U-008  |  | PATCH | /studies/{study-seq} | 내가 개설한 스터디 수정 |
| U-009-1  |  | PATCH | /studies/{study-seq}/end | 내가 개설한 스터디 종료 |
| U-009-2  |  | PATCH | /studies/{study-seq}/quit | 내가 포함된 스터디 탈퇴 |
| U-010  |  | PATCH | /studies/{study-seq}/start | 스터디 개설하기 |
| U-011  |  | PATCH | /studies/{study-seq}/recruit-end | 스터디 게시물 모집마감 |
| U-012  |  | GET | /studies/{study-seq}/applicants | 스터디 신청자 목록 |
| U-013  |  | POST | /studies/{study-seq}/applicants/{user-seq} | 스터디 신청자 승인 |
| U-014  |  | DELETE | /studies/{study-seq}/applicants/{user-seq} | 스터디 신청자 거절 |
| U-015  |  | DELETE | /studies/{study-seq}/kick/{user-seq} | 스터디원 강퇴 |
| U-016  |  | GET | /meetings | 개설한 자유열람실 조회 |
| U-017  |  | PATCH | /meetings/{meeting-seq} | 자유열람실 수정 |
| U-018  |  | DELETE | /meetings/{meeting-seq} | 자유열람실 삭제|
| U-019  |  | PATCH | /profile/image | 프로필 이미지 삭제 |
| N-001 | /notices | GET | ?page=&size= | 알림 목록 조회, 안 읽은 알림 개수 |
| N-002 |  | POST | /{notice-seq} | 알림 읽음 표시 토글 |
| R-001 | /reports | POST |  | 신고 생성 |
| T-001 | /todos | GET | ?date= | 투두리스트 + 투두 개수 조회 |
| T-002 |  | POST |  | 투두 추가 |
| T-003 |  | PATCH | /{todo-seq} | 투두 수정 및 완료 토글 |
| T-004 |  | DELETE | /{todo-seq} | 투두 삭제 |
| S-001 | /studies | GET | ?page=&type=&key= | 스터디 게시물 목록 조회 |
| S-002 |  | GET | /{study-seq} | 스터디 게시물 상세 조회 |
| S-003 |  | POST |  | 스터디 게시물 작성=스터디 생성 |
| S-004 |  | PUT | /{study-seq} | 스터디 게시물 수정 |
| S-005 |  | POST | /{study-seq}/application | 스터디 신청하기 |
| S-006 |  | POST | /{study-seq}/room | 스터디 입실 |
| S-007 |  | PATCH | /{study-seq}/room | 스터디 퇴실 |
| S-008 |  | GET | /{study-seq}/ban/{user-email} | 일시방출 누적횟수 확인 |
| S-009 |  | PATCH | /{study-seq}/ban/{user-email} | 스터디원 일시방출 하기 |
| S-010 |  | DELETE | /{study-seq}/application | 스터디 신청 취소 |
| L-001 | /logs | GET |  | 오늘의 공부 시간 조회 |
| M-001 | /meetings | GET | ?page=&type=&key= | 자유열람실 목록 조회 |
| M-002 |  | POST |  | 자유열람실 생성 |
| M-003 |  | GET | /{meeting-seq} | 자유열람실 상세조회 |
| M-004 |  | POST | /{meeting-seq}/room | 자유열람실 입실 |
| M-005 |  | DELETE | /{meeting-seq}/room | 자유열람실 퇴실  |
| M-006 |  | POST | /{meeting-seq}/kick/{user-email} | 자유열람실 강퇴 |
| B-001 | /bookmarks | GET |  | 자유열람실 즐겨찾기 목록 조회 |
| B-002 |  | POST | /{meeting-seq} | 자유열람실 즐겨찾기 등록 |
| B-003 |  | DELETE | /{meeting-seq} | 자유열람실 즐겨찾기 해제 |
| A-001 | /achievements | GET |  | 내 업적목록 조회 |
| A-002 |  | GET | /active | 대표 업적 seq 조회 |
| A-003 |  | PUT | /{achieve-seq} | 대표 업적 설정/해제 |
| SC-001 | /schedules | GET | ?date= | ‘오늘이 포함된 주’의 스터디 목록 조회 (위클리달력) |
| D-001 | /diaries | GET | ?date= | 해당 날짜의 하루기록 조회 |
| D-002 |  | POST |  | 해당 날짜의 하루기록 생성 |
| D-003 |  | PATCH | /{diary-seq} | 하루기록 수정 |
| D-004 |  | DELETE | /{diary-seq} | 하루기록 삭제 |
| ST-001  | /stats | GET | /year | 1년 통계 조회 |
| ST-002  |  | GET | ?date= | 하루 통계 상세 조회 |
| C-001  | /categories | GET | /favorite | 미팅/스터디 카테고리 목록 조회 |
| C-002  |  | GET | /report | 신고 카테고리 목록조회 |