# [level 2] 3월에 태어난 여성 회원 목록 출력하기 - 131120 

[문제 링크](https://school.programmers.co.kr/learn/courses/30/lessons/131120) 

### 구분

코딩테스트 연습 > SELECT

### 채점결과

합계: 100.0 / 100.0

### 제출 일자

2026년 12월 24일 11:38:55

### 배운 점  

=> 이번 문제는 앞선 문제들의 혼합의 형태여서 뭐 새로운 거를 배운 느낌은 따로 없다. 

### 다른 방법으로 풀이  


* LIKE 활용 
```sql
SELECT MEMBER_ID, MEMBER_NAME, GENDER, DATE_OF_BIRTH 
FROM MEMBER_PROFILE 
WHERE MONTH(DATE_OF_BIRTH) LIKE "%3" AND GENDER = 'W' AND TLNO IS NOT NULL ORDER BY MEMBER_ID ASC;
```
=> 예전에 LIKE 활용해서 MONTH 값 하는 것도 나왔는데 응용해서 여기에도 그대로 적용이 가능하다.  

* DATE_FORMAT활용
```sql
SELECT MEMBER_ID, MEMBER_NAME, GENDER, DATE_FORMAT(DATE_OF_BIRTH, '%Y-%m-%d') AS DATE_OF_BIRTH
FROM MEMBER_PROFILE
WHERE DATE_FORMAT(DATE_OF_BIRTH, '%m') = '03'
  AND GENDER = 'W'
  AND TLNO IS NOT NULL
ORDER BY MEMBER_ID ASC;
```

> 출처: 프로그래머스 코딩 테스트 연습, https://school.programmers.co.kr/learn/challenges
