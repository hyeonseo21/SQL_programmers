# [level 1] 12세 이하인 여자 환자 목록 출력하기 - 132201 

[문제 링크](https://school.programmers.co.kr/learn/courses/30/lessons/132201) 

### 구분

코딩테스트 연습 > SELECT

### 채점결과

합계: 100.0 / 100.0

### 제출 일자

2026년 12월 10일 18:43:20

### 배운점  

=> LIKE를 쓸 때는 WHERE절에서 이제 특정 열을 쓴 뒤에 (특정 열) LIKE ""  
=> 출력되는 결과 값에서 NULL이 있을 때 이 값을 다른 값으로 바꾸고 싶다면 IFNULL(열, "바꿀 값") AS ~의 꼴로 작성하면 된다.  

### 다른 방법으로 풀이

* COALESCE 함수 사용
```sql
SELECT  PT_NAME, PT_NO, GEND_CD, AGE, COALESCE(TLNO, "NONE") AS TLNO  
FROM PATIENT  
WHERE GEND_CD LIKE "%W" AND AGE <=12 ORDER BY AGE DESC, PT_NAME ASC;  
```
=> 이 함수는 두 개의 매개 변수 중에서 null 값이 아닌 첫 번째 애를 출력하게 된다. 그래서 TLNO에 null값이 오게 된다면 그 다음인 NONE은 확실히 널이 아니기 때문에 대신에 쟤가 출력되게 된다. 

> 출처: 프로그래머스 코딩 테스트 연습, https://school.programmers.co.kr/learn/challenges
