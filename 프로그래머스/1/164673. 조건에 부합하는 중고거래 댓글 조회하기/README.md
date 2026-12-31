# [level 1] 조건에 부합하는 중고거래 댓글 조회하기 - 164673 

[문제 링크](https://school.programmers.co.kr/learn/courses/30/lessons/164673) 

### 구분

코딩테스트 연습 > SELECT

### 채점결과

합계: 100.0 / 100.0

### 제출 일자

2026년 12월 31일 19:39:37

### 배운점  
뭔가 이렇게 많은 칼럼이 있고 그 중에서 일부 뽑는 거라서 파악하는데 시간이 좀 걸렸다.  
크기가 좀 작다면 바로 문제부터 읽어도 되지만 좀 길고 조인을 통해서 양쪾의 칼럼 모두 뽑아야 한다면, 그때는 문제 읽기 전에 미리 테이블에서 뭐가 뭘 의미하는지 훑고 넘어가자  
=> 또 가장 LIKE "%" 이 % 쓰는 거 잊었었다 그러면 안 된다. 

### 다른 방법으로 풀기
* YEAR, MONTH 함수 활용
* DATE_FORMAT 함수 활용
```sql
SELECT B.TITLE, B.BOARD_ID, R.REPLY_ID, R.WRITER_ID, R.CONTENTS, R.CREATED_DATE
FROM USED_GOODS_BOARD AS B JOIN USED_GOODS_REPLY AS R USING(BOARD_ID)
WHERE B.CREATED_DATE DATE_FORMAT(B.CREATED_DATE, '%Y-%m')'2022-10' ORDER BY R.CREATED_DATE, B.TITLE;
```
=> 아직 익숙하지는 않지만 이런식으로도 쓸 수 있따. 
=> 이때 연도는 Y 달은 m이다. 대문자 소문자 구분해야 한다.   

또 추가적으로 지금은 테이블에 초까지는 안 들어가져 있지만 만약 그렇게 되어있어서 연도와 달만 뽑고 싶다면 마찬가지로 DATE_FORMAT을 활용 가능하다.  
```sql
SELECT 
    B.TITLE, 
    B.BOARD_ID, 
    R.REPLY_ID, 
    R.WRITER_ID, 
    R.CONTENTS, 
    DATE_FORMAT(R.CREATED_DATE, '%Y-%m-%d') AS CREATED_DATE
FROM USED_GOODS_BOARD AS B
JOIN USED_GOODS_REPLY AS R USING(BOARD_ID)
WHERE B.CREATED_DATE LIKE '2022-10%'
ORDER BY R.CREATED_DATE ASC, B.TITLE ASC;
```

=> 또 지금은 데이터 수가 적고 기간 범위값이 아니라서 그냥 단순하게 작성하였지만 만약 범위값으로 출력된다면 idx 활용할 것도 알아야 한다. 


> 출처: 프로그래머스 코딩 테스트 연습, https://school.programmers.co.kr/learn/challenges
