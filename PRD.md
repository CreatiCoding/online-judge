# PRD: 백준 온라인 저지 클론 (Baekjoon Online Judge Clone)

## 1. 프로젝트 개요

### 1.1 목적
백준 온라인 저지(acmicpc.net)의 핵심 기능을 클론하여 알고리즘 문제 풀이 플랫폼을 직접 구현하고 이해한다. 학습 및 포트폴리오 목적의 프로젝트이며, 저작권 관련 이슈 발생 시 즉시 삭제한다.

### 1.2 대상 사용자
- 알고리즘 및 코딩테스트 준비 중인 개발자
- 컴퓨터과학 학생
- 프로그래밍 대회 참가자

### 1.3 핵심 가치
- 문제 풀이 → 즉시 채점 → 결과 확인의 빠른 피드백 루프
- 난이도별/태그별 체계적인 문제 분류
- 개인 풀이 이력 및 통계 추적

---

## 2. 기술 스택 (제안)

| 영역 | 기술 |
|------|------|
| Frontend | React (Next.js), TypeScript, Tailwind CSS |
| Backend | Node.js (Express) 또는 Go |
| Database | PostgreSQL (문제/유저), Redis (채점 큐/캐시) |
| Judge | 격리 실행: Docker + seccomp sandbox |
| 코드 에디터 | Monaco Editor (VS Code 기반) |
| 인증 | JWT + OAuth (GitHub, Google) |
| 파일 스토리지 | S3 호환 (문제 이미지, 테스트케이스) |

---

## 3. 사이트 구조 (IA)

```
/                         홈
/problem/list             문제 목록
/problem/{id}             문제 상세
/submit/{id}              코드 제출
/status                   채점 현황
/result/{submission_id}   제출 결과
/user/{handle}            유저 프로필
/ranking                  랭킹
  /ranking/users          유저 랭킹
  /ranking/schools        학교 랭킹
/group                    그룹 목록
/group/{id}               그룹 상세
/board                    게시판 목록
  /board/free             자유게시판
  /board/qna              질문 & 답변
  /board/notice           공지사항
/class                    단계별 풀어보기 (클래스)
/workbook                 문제집
/contest                  대회
/login                    로그인
/register                 회원가입
/settings                 계정 설정
```

---

## 4. 기능 명세

### 4.1 인증 / 계정

#### FR-AUTH-01: 회원가입
- 아이디(영문+숫자, 3~20자), 비밀번호(8자 이상), 이메일, 닉네임 입력
- 이메일 인증 링크 발송
- OAuth 소셜 로그인(GitHub, Google) 지원

#### FR-AUTH-02: 로그인 / 로그아웃
- 세션 기반 또는 JWT Bearer 토큰
- 자동 로그인(Remember me) 옵션
- 비밀번호 찾기 (이메일 재설정)

#### FR-AUTH-03: 계정 설정
- 프로필 사진, 자기소개, 소속 학교/기관 수정
- 비밀번호 변경
- 이메일 알림 설정

---

### 4.2 문제 (Problem)

#### FR-PROB-01: 문제 목록 (`/problem/list`)
- 전체 문제 페이지네이션 (기본 100개/페이지)
- **필터링**: 난이도(Bronze~Ruby), 알고리즘 태그, 언어별 정답 여부
- **정렬**: 문제번호, 제목, 정답률, 제출 수, 맞힌 사람 수
- **검색**: 문제 번호 또는 제목 키워드 검색
- 로그인 시 내가 푼 문제 / 시도한 문제 / 안 푼 문제 표시 (배경색 구분)

#### FR-PROB-02: 문제 상세 (`/problem/{id}`)
- **문제 구성 요소**
  - 문제 번호 및 제목
  - 시간 제한, 메모리 제한
  - 문제 설명 (수식 포함, KaTeX 렌더링)
  - 입력 형식
  - 출력 형식
  - 예제 입력/출력 (복사 버튼 포함)
  - 힌트 (선택)
  - 출처 (출전 대회, 원문 링크)
  - 알고리즘 분류 (스포일러 처리)
- **사이드 정보**: 제출/정답/정답률, 제출 가능 언어 목록
- **하단 탭**: 맞힌 사람 목록, 상위 코드(Open), 질문 게시판

#### FR-PROB-03: 문제 등록 (관리자)
- 제목, 본문(마크다운+LaTeX), 시간/메모리 제한 입력
- 테스트케이스 업로드 (in/out 파일 쌍)
- 스페셜 저지(Special Judge) 스크립트 업로드
- 태그, 난이도, 출처 설정

---

### 4.3 코드 제출 및 채점 (Submission / Judge)

#### FR-JUDGE-01: 코드 제출 (`/submit/{id}`)
- **지원 언어** (최소): C, C++17, Java 21, Python 3, PyPy3, Kotlin, Go, Rust
- Monaco Editor (구문 강조, 자동 완성)
- 파일 업로드 대체 제출 지원
- 코드 공개 여부 선택 (공개/비공개)

#### FR-JUDGE-02: 채점 큐 및 실행
- 제출 즉시 큐에 등록, 채점 상태 실시간 업데이트 (WebSocket 또는 SSE)
- 채점 단계: `대기 중` → `채점 중` → `결과`
- **채점 결과 종류**

  | 코드 | 설명 |
  |------|------|
  | AC | 맞았습니다!! |
  | WA | 틀렸습니다 |
  | TLE | 시간 초과 |
  | MLE | 메모리 초과 |
  | RE | 런타임 에러 |
  | CE | 컴파일 에러 (에러 메시지 표시) |
  | OLE | 출력 초과 |

- 메모리/시간 사용량 표시

#### FR-JUDGE-03: Sandbox 보안
- Docker 컨테이너 격리, seccomp 시스템콜 화이트리스트
- 네트워크 차단
- 파일시스템 read-only 마운트
- PID, 프로세스 수 제한

#### FR-JUDGE-04: 채점 현황 (`/status`)
- 전체 제출 실시간 스트림 (최신 50개)
- **필터**: 문제 번호, 언어, 결과, 유저 핸들
- 본인 제출만 보기 토글

#### FR-JUDGE-05: 제출 결과 상세 (`/result/{id}`)
- 제출 코드 보기 (비공개 제출은 본인만)
- 채점 각 테스트케이스 결과 (정답/오답 여부, 시간/메모리)

---

### 4.4 유저 프로필 (`/user/{handle}`)

#### FR-USER-01: 프로필 페이지
- 아바타, 닉네임, 가입일, 소속
- **통계**: 총 제출 수, 맞힌 문제 수, 정답률
- **티어 배지**: Solved.ac 연동 또는 자체 티어 계산
- **언어별 제출 비율** (파이 차트)
- **잔디(히트맵)**: 최근 1년 제출 달력
- **푼 문제 목록**: 난이도별 색상 구분 태그 나열

#### FR-USER-02: 팔로우 / 친구
- 팔로우/언팔로우 기능
- 팔로워/팔로잉 목록

---

### 4.5 랭킹 (`/ranking`)

#### FR-RANK-01: 유저 랭킹
- 기준: 맞힌 문제 수, 정답률, 제출 수
- 전체 / 학교별 / 국가별 필터
- 페이지네이션 (100명/페이지)
- 내 순위 고정 표시

#### FR-RANK-02: 학교 랭킹
- 소속 학교 인증 유저 기준 집계
- 학교 평균 문제 수, 참여 인원

---

### 4.6 단계별 풀어보기 / 클래스 (`/class`)

#### FR-CLASS-01: 클래스 목록
- Class 1 ~ Class 10 (또는 그 이상)
- 각 클래스 설명, 필수 문제 목록, 추천 문제
- 완료율 프로그레스 바 (로그인 시)

#### FR-CLASS-02: 문제집 (`/workbook`)
- 공개 문제집 생성/편집/삭제
- 문제집에 문제 추가/제거
- 문제집 좋아요, 저장(북마크)
- 내 문제집 / 공개 문제집 탭

---

### 4.7 그룹 (`/group`)

#### FR-GROUP-01: 그룹 목록 및 생성
- 그룹 이름, 설명, 공개/비공개 설정
- 초대 코드 또는 가입 신청

#### FR-GROUP-02: 그룹 상세
- 그룹 구성원 목록 및 순위
- 그룹 전용 문제집/대회 개설
- 그룹 공지사항 게시판

---

### 4.8 대회 (`/contest`)

#### FR-CONTEST-01: 대회 목록
- 예정/진행 중/종료 대회 탭 구분
- 대회 이름, 시작/종료 시간, 참가자 수 표시

#### FR-CONTEST-02: 대회 진행
- 대회 전용 문제 보기 (시작 전 잠금)
- 스코어보드 실시간 업데이트
- 대회 종료 후 풀이 공개

---

### 4.9 게시판 (`/board`)

#### FR-BOARD-01: 게시판 종류
| 게시판 | 설명 |
|--------|------|
| 공지사항 | 운영진 공지 (관리자만 작성) |
| 자유게시판 | 일반 자유 주제 |
| 질문 & 답변 | 문제 관련 질문 (문제 번호 태그) |
| 알고리즘 강의 | 알고리즘 설명 글 |

#### FR-BOARD-02: 게시글 기능
- 작성/수정/삭제 (본인 및 관리자)
- 마크다운 + KaTeX 렌더링
- 코드 블록 구문 강조
- 댓글 / 대댓글 (1 depth)
- 추천(좋아요), 신고
- 스포일러 접기/펼치기

---

### 4.10 관리자 (Admin)

#### FR-ADMIN-01: 관리 기능
- 문제 CRUD, 테스트케이스 관리
- 유저 정지/탈퇴 처리
- 대회 생성 및 관리
- 채점 서버 상태 모니터링
- 공지사항 작성

---

## 5. 비기능 요건 (Non-Functional Requirements)

### 5.1 성능
- 문제 목록 페이지 로딩 **< 500ms** (캐시 히트 기준)
- 채점 결과 반환 **< 5초** (평균, 단순 문제 기준)
- 동시 채점 처리 **≥ 50 submissions/sec** (수평 확장 가능)

### 5.2 보안
- SQL Injection, XSS, CSRF 방어
- 코드 실행 완전 격리 (Sandbox)
- Rate Limiting: 제출 1회/5초 per user
- HTTPS 강제

### 5.3 접근성
- 반응형 웹 (모바일 지원)
- 다크 모드 지원
- 키보드 내비게이션

---

## 6. 데이터 모델 (핵심 엔티티)

```
User
  - id, handle, email, password_hash
  - display_name, bio, school
  - created_at, role(user/admin)

Problem
  - id, title, time_limit_ms, memory_limit_mb
  - description, input_desc, output_desc
  - difficulty, source, tags[]
  - created_at, is_public

TestCase
  - id, problem_id, input, output, is_sample

Submission
  - id, user_id, problem_id, language
  - code, result, time_ms, memory_kb
  - submitted_at, is_public

Post (게시글)
  - id, board_type, user_id, title, content
  - created_at, updated_at, view_count, like_count

Comment
  - id, post_id, parent_id, user_id, content, created_at

Workbook
  - id, user_id, title, description, is_public
  - problems[]

Group
  - id, name, description, owner_id, is_public, invite_code

Contest
  - id, title, start_at, end_at, is_public
  - problems[], participants[]
```

---

## 7. MVP 범위 (1차 개발)

1차 MVP에서 구현할 기능:

- [x] 회원가입 / 로그인 (이메일)
- [x] 문제 목록 (필터 + 검색)
- [x] 문제 상세 페이지 (KaTeX 렌더링)
- [x] 코드 제출 (Monaco Editor)
- [x] 채점 시스템 (Docker Sandbox, C++/Python/Java)
- [x] 채점 현황 페이지 (실시간)
- [x] 유저 프로필 (통계, 히트맵)

2차에서 추가할 기능:
- 랭킹, 그룹, 대회, 게시판, 문제집, 클래스

---

## 8. 마일스톤

| 단계 | 기간 | 내용 |
|------|------|------|
| Phase 0 | 1주 | DB 스키마 설계, 인프라 셋업 |
| Phase 1 | 3주 | 인증, 문제 CRUD, 기본 UI |
| Phase 2 | 3주 | 채점 엔진(Sandbox), 제출/결과 |
| Phase 3 | 2주 | 유저 프로필, 랭킹 |
| Phase 4 | 3주 | 게시판, 문제집, 그룹 |
| Phase 5 | 2주 | 대회, 관리자 패널 |
| Phase 6 | 1주 | 성능 최적화, 보안 강화, QA |

---

## 9. 참고 사이트

- [Baekjoon Online Judge](https://www.acmicpc.net) (클론 대상)
- [Solved.ac](https://solved.ac) (티어 시스템 참고)
- [Codeforces](https://codeforces.com) (대회 시스템 참고)
- [DMOJ](https://dmoj.ca) (오픈소스 저지 참고)
