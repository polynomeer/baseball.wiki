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
