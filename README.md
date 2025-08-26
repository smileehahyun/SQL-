# SQL-
프로그래머스 SQL 고득점 KIT
8.26
SQL SELECT 1-10


📘 SQL 개념 정리 모음
1. 날짜 포맷팅 (DATE_FORMAT / TO_CHAR / FORMAT)

MySQL

SELECT DATE_FORMAT(created_date, '%Y-%m-%d') AS day FROM table;


Oracle

SELECT TO_CHAR(created_date, 'YYYY-MM-DD') AS day FROM table;


SQL Server

SELECT FORMAT(created_date, 'yyyy-MM-dd') AS day FROM table;


👉 DATE_FORMAT / TO_CHAR / FORMAT 을 사용해서 원하는 형태(YYYY-MM, YYYY-MM-DD, HH24:MI:SS)로 출력한다.

2. SQL 실행 순서

작성 순서: SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY
실행 순서:

FROM / JOIN

WHERE

GROUP BY

HAVING

SELECT

DISTINCT

ORDER BY

LIMIT / OFFSET

👉 눈에 보이는 SELECT 순서와 다르다는 점을 반드시 기억!

3. 별칭(alias) 사용 규칙

AS created_date ✅

AS UR.CREATED_DATE ❌ (점(.) 포함 불가)

필요하면 백틱(`)으로 감싸 사용 가능:

DATE_FORMAT(created_date, '%Y-%m') AS `created_date`

4. WHERE 조건식

문자열 비교: = 사용

WHERE name = ''


NULL 비교: IS NULL 또는 IS NOT NULL

WHERE name IS NULL


👉 IS는 NULL 전용, 빈 문자열은 반드시 =으로 비교해야 한다.

5. ORDER BY 정렬

오름차순(기본값): ASC → 숫자(작은→큰), 날짜(과거→최근), 문자열(사전순)

내림차순: DESC → 숫자(큰→작은), 날짜(최근→과거), 문자열(역순)

ORDER BY created_date DESC, title ASC;


👉 여러 컬럼을 같이 정렬할 수도 있다.

6. 빈도 계산 (COUNT, GROUP BY)

특정 값이 몇 번 나왔는지 세기

SELECT 컬럼명, COUNT(*) AS freq
FROM 테이블명
GROUP BY 컬럼명
ORDER BY freq DESC;


조건별 빈도 (CASE WHEN)

SELECT
  SUM(CASE WHEN status = 'SUCCESS' THEN 1 ELSE 0 END) AS success_count,
  SUM(CASE WHEN status = 'FAIL' THEN 1 ELSE 0 END) AS fail_count
FROM transactions;

7. 날짜 조건 필터링

특정 연월만 선택

WHERE DATE_FORMAT(created_date, '%Y-%m') = '2022-10'


범위로 필터링 (더 안전)

WHERE created_date >= '2022-10-01'
  AND created_date < '2022-11-01'

✅ 기억 포인트

날짜 출력은 DATE_FORMAT / TO_CHAR / FORMAT

SQL 실행 순서: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY

IS는 NULL 전용, 빈 문자열은 =로 비교

정렬은 기본 ASC = 사전순

빈도 계산 = COUNT + GROUP BY

👉 이걸 README.md에 올리면 깔끔하게 SQL 기초 컨셉 정리 문서가 될 거예요.

혹시 제가 오늘 정리한 것들에 예제 테이블 + 출력 예시까지 붙여드릴까요? (깃허브에 올리면 더 이해하기 쉽습니다)
