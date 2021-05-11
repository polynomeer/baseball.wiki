# Development Log

## 2021-05-03 (월)

### 공통

- [x] 요구사항 분석
- [x] 기본적인 협업 규칙을 wiki에 정리
- [x] API 설계 및 Document 작성

### Frontend 

### Backend

**Discussed Issue**
- 엔티티 및 테이블 설계
- DTO 설계

----

## 2021-05-07 (금)

### 공통

- [x] API 설계 변경

### Frontend 

### Backend

**Discussed Issue**
- 다른 테이블의 키값을 연관관계 없이 칼럼에 저장하는 것이 바람직한가?
  - 제약조건이 없어서 실제로 해당 테이블에는 없는 값이 들어와도 검증할 수 없다.
- 배열을 DB 테이블에 저장하는 방법
  - `"[\"element1\", \"element2\", \"element3\"]"`와 같은 문자열로 변환 후 DB에 저장
  - 그냥 배열에 해당하는 별도의 테이블을 만들어서 저장 -> Inning 테이블을 별도로 관리하기로 결정
  - ???


## 2021-05-10 (월)

### 공통

### Frontend 

### Backend
- [x] `GET /main` 응답 로직 구현
- [x] `GET /games/{game_id}` 응답 로직 구현

**Discussed Issue**
- Aggregate Root를 `Game`과 `Team` 두 개로만 정하여 구현하는 데 어려움.
  - Aggregate Root를 총 4개로 우선 구현 -> `Game`, `Team`, `Inning`, `Playing`

<img width="766" alt="2021-05-12_01-15-34" src="https://user-images.githubusercontent.com/62940574/117849987-d4958b00-b2bf-11eb-9b87-ffddfcff2f94.png">

## 2021-05-11 (화)

### 공통

- [x] API 설계 변경

### Frontend 

### Backend

- [x] 현재까지 완료한 내용 배포
- [x] CORS 이슈 `@CrossOrigin`으로 임시적인 해결
- [x] `GET /games/{game_id}/scores` 응답 로직 구현
- [x] `GET /games/{game_id}/squads` 응답 로직 구현
- [x] `GET /games/{game_id}`에 대한 응답 데이터에서 player목록이 번호 순으로 정렬되도록 변경

**Discussed Issue**
- 현재 게임을 시작하고 다시 돌아갔다가 다시 들어오면 `inning` 테이블에 중복된 `game_id`가 쌓인다.
- 게임 종료 시 `is_end` 칼럼의 값으로 소프트 딜리트 구현하는 것으로 결정.
- `game` 테이블에 `is_playing` 칼럼은 삭제해야할 것 같다.