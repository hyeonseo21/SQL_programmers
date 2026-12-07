# [level 1] 조건에 맞는 도서 리스트 출력하기 - 144853 

[문제 링크](https://school.programmers.co.kr/learn/courses/30/lessons/144853) 

### 구분

코딩테스트 연습 > SELECT

### 채점결과

합계: 100.0 / 100.0

### 제출 일자

2026년 12월 07일 18:22:34

### 배운점  
=> mysql에서 단순하게 DATE 속성에 대해 일부 값 뽑아내고 싶다면, YEAR()/ MONTH()/ DAY()/ MINUTE() / HOUR() /SECOND()를 사용해도 된다.  

### 다른 방법으로 풀이

*  DATE_FORMAT()활용
```sql
SELECT BOOK_ID, DATE_FORMAT(PUBLISHED_DATE, '%Y-%m-%d') AS PUBLISHED_DATE
FROM BOOK
WHERE DATE_FORMAT(PUBLISHED_DATE, '%Y') = '2021'
  AND CATEGORY = '인문'
ORDER BY PUBLISHED_DATE ASC;
```
=> 이렇게 작성하면 이제 DATE 타입에서 연도에 해당하는 값을 뽑아올 수 있게 된다.  

* LIKE 활용
```sql
SELECT BOOK_ID, DATE_FORMAT(PUBLISHED_DATE, '%Y-%m-%d') AS PUBLISHED_DATE
FROM BOOK
WHERE PUBLISHED_DATE LIKE '2021%'
  AND CATEGORY = '인문'
ORDER BY PUBLISHED_DATE ASC;
```
=> DATE에서 특정 값 뽑을 때 역시 LIKE에 대응해서 뽑아올 수 있다.  
=> 이게 가능한 이유는 DATE는 정수 즉 숫자 형태로 저장되지만 LIKE와 만날 시 오류내지 않고 DATE값을 문자열로 변환한 뒤에 비교하기 때문이다. 


> 출처: 프로그래머스 코딩 테스트 연습, https://school.programmers.co.kr/learn/challenges
