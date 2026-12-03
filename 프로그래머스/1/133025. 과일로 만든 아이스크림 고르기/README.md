# [level 1] 과일로 만든 아이스크림 고르기 - 133025 

[문제 링크](https://school.programmers.co.kr/learn/courses/30/lessons/133025) 

### 구분

코딩테스트 연습 > SELECT

### 채점결과

합계: 100.0 / 100.0

### 제출 일자

2026년 12월 03일 19:17:22

### 배운점

총주문량이 큰 것부터이므로 오름차순이 아니라 내림차순을 해야 했다. `ASC` 쓰고 괜히 헤맸다.  
(일반적인 조인 해결법)

---

### 다른 방법으로 풀이

- **(NATURAL JOIN 사용법)**
```sql
SELECT FLAVOR
FROM FIRST_HALF AS F
NATURAL JOIN ICECREAM_INFO AS I
WHERE F.TOTAL_ORDER > 3000
  AND I.INGREDIENT_TYPE = 'fruit_based'
ORDER BY F.TOTAL_ORDER DESC;

```

어차피 자연조인 하는 거 이렇게 쓰면 좀 더 간단하게 작성할 수 있다.

여기서 알아둘 부분은 NATURAL JOIN 쓰는 부분이 FROM절에서 한 개 테이블 작성하고 다른 테이블 쓰기 전에 그 부분에 써야 한다.```


- **(JOIN USING(칼럼) 사용법)**

```SQL
SELECT F.FLAVOR
FROM FIRST_HALF AS F
JOIN ICECREAM_INFO AS I USING (FLAVOR)
WHERE F.TOTAL_ORDER > 3000
  AND I.INGREDIENT_TYPE = 'fruit_based'
ORDER BY F.TOTAL_ORDER DESC;
```

NATURAL JOIN 쓰는 부분과 같은 부분에서 JOIN으로 쓸 수도 있다. 이때 조인에 사용되는 속성은 USING 뒤에 () 괄호 안에 적어야 한다. 괄호 조심.


- **(JOIN ON (조인 조건 직접 기술) 사용법)**

```SQL
SELECT F.FLAVOR
FROM FIRST_HALF AS F
JOIN ICECREAM_INFO AS I ON (F.FLAVOR = I.FLAVOR)
WHERE F.TOTAL_ORDER > 3000
  AND I.INGREDIENT_TYPE = 'fruit_based'
ORDER BY F.TOTAL_ORDER DESC;
```

바로 위 방법과 거의 유사하나, 위에는 칼럼만 쓰면 알아서 조인해 준다면 ON을 쓸 때는 조인 조건을 직접 기술해야 한다는 차이점이 있다.


- **(IN 서브쿼리 사용법)**

```SQL
SELECT FLAVOR
FROM FIRST_HALF
WHERE TOTAL_ORDER > 3000
  AND FLAVOR IN (
      SELECT FLAVOR
      FROM ICECREAM_INFO
      WHERE INGREDIENT_TYPE = 'fruit_based'
  )
ORDER BY TOTAL_ORDER DESC;
```
당연히 너무나도 조인 문제라고 생각해서 서브쿼리 활용할 생각을 못했다. 실제로는 조인보다 서브쿼리가 더 유용한 경우가 많으니 습관적으로 서브쿼리도 생각하자.


- **(EXISTS 서브쿼리 사용법)**

```SQL
SELECT FLAVOR
FROM FIRST_HALF
WHERE TOTAL_ORDER > 3000
  AND EXISTS (
      SELECT *
      FROM ICECREAM_INFO
      WHERE INGREDIENT_TYPE = 'fruit_based'
        AND FIRST_HALF.FLAVOR = ICECREAM_INFO.FLAVOR
  )
ORDER BY TOTAL_ORDER DESC;
```

EXISTS는 비교적 IN에 비해 익숙하진 않지만 이것도 연습해야 한다.


- **(LEFT JOIN ~ ON 사용법)**

```SQL
SELECT F.FLAVOR
FROM FIRST_HALF AS F
LEFT JOIN ICECREAM_INFO AS I ON I.FLAVOR = F.FLAVOR
WHERE F.TOTAL_ORDER > 3000
  AND I.INGREDIENT_TYPE = 'fruit_based'
ORDER BY F.TOTAL_ORDER DESC;
```
이 방법은 전혀 생각도 못했는데 문제가 나오면 결국에는 내부 조인과 동일한 결과를 냄을 알아야 하니까 알아두자.

내부 조인과 같게 취급되는 이유는 왼쪽 조인으로 조인에 포함되지 않은 레코드까지 다 처리된 다음에 WHERE절로 넘어가기 때문이다. 그래서 거기서 INGREDIENT_TYPE 칼럼에서 거르게 된다.

> 출처: 프로그래머스 코딩 테스트 연습, https://school.programmers.co.kr/learn/challenges
