# [level 1] 흉부외과 또는 일반외과 의사 목록 출력하기 - 132203 

[문제 링크](https://school.programmers.co.kr/learn/courses/30/lessons/132203) 

### 구분

코딩테스트 연습 > SELECT

### 채점결과

합계: 100.0 / 100.0

### 제출 일자

2026년 12월 11일 19:10:23

### 다른 방법으로 풀이  

* 합집합 사용법
```sql
(SELECT DR_NAME, DR_ID, MCDP_CD, HIRE_YMD
FROM DOCTOR
WHERE MCDP_CD = "CS")
UNION
(SELECT DR_NAME, DR_ID, MCDP_CD, HIRE_YMD
FROM DOCTOR
WHERE MCDP_CD = "GS")
ORDER BY HIRE_YMD DESC, DR_NAME ASC;
```
- 만약에 조건이 &&로 된다면 서브쿼리를 활용해서 즉, IN, EXISTS를 활용해서 해결하면 된다.  
- 하지만 이 문제처럼 조건이 ||인 경우라면, 푼 방법처럼 OR로 해결해도 되고 아니면 위처럼 합집합을 사용해도 된다.  
- 또 참고로 UNION은 합집합 연산 한 뒤에 중복을 제거하는데, 우리가 구하고자 하는 문제에서는 중복 레코드가 존재할 수 없는 형태이다. 그렇기에 제거라는 불필요한 과정을 거치지 않고 그냥 UNION ALL을 써도 됐다.

* IN 사용법
```sql
SELECT DR_NAME, DR_ID, MCDP_CD, HIRE_YMD
FROM DOCTOR
WHERE MCDP_CD IN ('CS', 'GS')
ORDER BY HIRE_YMD DESC, DR_NAME ASC;
```
- 이 방법처럼 IN을 쓸 수도 있다.  
- 내가 맨처음 풀 때 썼던 방법은 OR였는데 그렇게 하면 조건을 추가할 때마다 반복되는 부분이 생기게 된다. 하지만 이렇게 IN으로 쓰게 된다면 쉽게 추가할 수 있게 된다. 이게 더 권고된다.  
- 여태까지 IN은 서브쿼리의 형태로 사용하는 것에 익숙해져 있었는데 이렇게 내가 직접 안에 조건을 넣어서 다중 값을 반환하는 형태로 만들어도 된다. 이것도 익숙해져야 한다. 

> 출처: 프로그래머스 코딩 테스트 연습, https://school.programmers.co.kr/learn/challenges
