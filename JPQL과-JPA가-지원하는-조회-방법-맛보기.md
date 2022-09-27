## **JPA가 지원하는 검색 방법**

- **JPQL**: JPQL을 이해해야 나머지도 이해할 수 있다.
- **Criteria 쿼리**: JPQL을 편하게 작성하도록 도와주는 API, 빌더 클래스 모음
- **네이티브 SQL**: JPA에소 JPQL 대신 직접 SQL을 사용할 수 있다.
- **QueryDSL**: Criteria 쿼리처럼 JPQL을 편하게 작성하도록 도와주는 빌더 클래스 모음
- **JDBC 직접 사용, Mybatis 처럼 SQL 매퍼 프레임워크 사용**: 필요하면 JDBC를 직접 사용할 수 있다.

### More

### **Criteria**

- JPQL을 생성하는 빌더 클래스
- 문자가 아닌 프로그래밍 코드로 JPQL을 작성할 수 있다는 점이 장점
    - **문자 기반 쿼리의 단점**: 컴파일 시점에 오류를 발견할 수 없다. 무조건 런타임 시점에 오류 발견됨
    - JPQL은 문자 기반 쿼리
- 컴파일 시점에 오류를 발견할 수 있다
- IDE를 사용하면 코드 자동완성을 지원
- 동적 쿼리를 작성하기 편하다.
- 복잡하고 장황하다는 단점이 있다.
    - 사용하기 불편한 건 물론이고 Criteria로 작성한 코드도 한눈에 들어오지 않는다.

### **QueryDSL**

- criteria처럼 JPQL 빌더 역할
- 코드 기반이면서 단순하고 사용하기 쉽다.
- JPQ 표준은 아니고 오픈소스 프로젝트
- 현재 스프링 데이터 프로젝트가 지원할 정도로 많이 기대되는 프로젝트
- 어노테이선 프로세서를 사용해서 쿼리 전용 클래스를 만들어야 한다.

### **네이티브 SQL**

- SQL 힌트같은 특정 db에서만 동작하는 기능을 쓸 때 이용
- 특정 db에 의존해야 하는 SQL을 작성해야 한다는 단점
    - db를 변경하면 네이티브 SQL도 변경해야 한다.

### **JDBC 직접 사용**

- JDBC나 마이바티스를 JPA와 함께 사용하면 JPA를 우회하는 방법이기 때문에 영속성 컨텍스트를 적절한 시점에 강제로 플러시해야 한다. → 영속성 컨텍스트에 남아있는 변경된 내용을 db에 적용해야 하기 때문에
- JPA를 우회해서 SQL을 실행하기 직전에 영속성 컨텍스트를 수동으로 플러시헤서 db와 영속성 컨텍스트를 동기화해야 한다.
    - 스프링 프레임쿼크의 AOP를 적절히 활용해서 JPQ를 우회하여 데이터베이스에 접근하는 메서드를 호출할 때마다 영속성 컨텍스트를 플러시하면 된다.

## **JPA의 일반적인 검색방법**

- 식별자로 조회 EntityManager.find()
- 객체 그래프 탐색(a.getB().getC())
- 이 둘을 이용하여 **모든 회원 엔티티를 메모리에 올려두고 애플리케이션에서 조건을 걸어 검색하는 것은 현실성이 없다.**
- 데이터는 db에 있으므로 SQL로 필요한 내용을  최대한 걸러서 조회해야 한다.
- ORM을 사용하명 **db Table이 아닌 엔티티 객체를 대상으로 개발하므로 검색도 table이 아닌 엔티티 객체를 대상으로 하는 방법이 필요** → **JPQL 사용**

## **JPQL**

- 테이블이 아닌 엔티티 객체를 대상으로 조회(검색)하는 객체지향 쿼리
- 객체지향 SQL : 문법이 SQL과 비슷
- **SQL보다 간결**
- **SQL를 추상화해서 특정 db sql에 의존하지 않는다.**
- 데이터 베이스 방언만 변경하면 JPQL을 수정하지 않아도 자연스럽게 db를 변경할 수 있다.
- SQL 이 db table을 대상으로 하는 데이터 중심의 쿼리라면 JPQL은 엔티티 객체를 대상으로 하는 객체지향 쿼리다.
- JPA는 JPQL을 분석한 다음 적절한 SQL로 변환하여 db를 조회, 조회한 결과로 엔티티 객체를 생성하여 반환
- JDBC는 위치 기준 파라미터 바인딩만 지원하지만 JPQL은 이름 기준 파라미터 바인딩도 지원
    - 이름 기준 파라미터 바인딩 방식을 사용하는 것이 더 명확
    - 파라미터 바인딩 방식은 선택이 아닌 필수 p359 → 애플리케이션과 db 모두 해당 쿼리의 파싱 결과를 재사용할 수 있어 전체 성능이 올라간다.
- 페이징 API 지원 → p364

## **JPQL 사용법 중 헷갈릴 수 있는 것들**

ex) (”SELECT m FROM Member m”, Member.class)

- 별칭은 필수
- 임베디드 타입은 조회의 시작점이 될 수 없다.

ex) (”SELECT m.address FROM Member m”, Address.class)

- 임베디드 타입은 엔티티 타입이 아닌 값 타입이다. 따라서 이렇게 직접 조회한 임베디드 타입은 영속성 컨텍스트에서 관리되지 않는다.

ex)(”SELECT new UserDto([m.name](http://m.name/), m.age) From Member m”)

- New 명령어 사용
- 패키지 명을 포함한 전체 클래스 명을 입력해야 한다.
- 순서와 타입이 일치하는 생성자가 필요한다.

## **JPQL 조인**

- inner join
- outer join

### F**etch join**

`select m from member m join fetch m.team`

- **JPQL에서 성능 최적화를 위해 제공하는 기능**
- 별칭을 사용할 수 없다.
- 하이버네이트는 별칭을 허용
- **지연로딩이 일어나지 않는다**
    - 프록시가 아닌 실제 엔티티이므로 회원 엔티티가 영속성 컨텍스트에서 분리되어 준영속 상태가 되어도 연관팀을 조회할 수 있다.
- 지연 로딩이 아니므로 준영속 상태에서도 객체 그래프를 탐색할 수 있다.
- 패치 조인을 사용하면 연관된 엔티티도 한 번에 조회된다는 장점
    - 즉시 로딩을 사용하면 연관 엔티티를 조회하기 위해 쿼리가 한 번 더(한 번 이상일 수도) 실행된다.
- **sql 호출 횟수를 줄여 성능을 최적화** 할 수 있다.
- 패치 조인은 클로벌 로딩 전략보다 우선한다.
    - 글로벌 로딩 전략을 지연 로딩으로 설정해도 JPQL에서 페치 조인을 사용하면 페치 조인이 적용된다.

**단점** 

- 페치 조인 대상에는 별칭을 줄 수 없다.
- 둘 이상의 컬렉션을 페치할 수 없다.
- 컬렉션을 페치 조인하면 페이징 API를 사용할 수 없다.

페치 초인은 객체 그래프를 유지할 때 사용하면 효과적이지만, 여러 테이블을 조인해서 엔티티가 가진 모양이 아닌 전혀 다른 결과를 내야 한다면 억지로 페치 조인을 사용하기 보다는 여러 테이블에서 필요한 필드들만 조회해서 DTO로 반환하는 것이 효과적일 수 있다. 

### **inner join(outer join도 마찬가지) vs fetch join  실제 쿼리 비교**

```sql
inner join 

jpql: SELECT r 
        FROM reservation INNER JOIN r.coach c 
        WHERE c.name =:coachName

->

sql: SELECT 
        r.ID AS ID,
        r.dateTime AS DATETIME, 
        r.COACH_ID AS COACH_ID
        FROM RESERVATION R INNER JOIN COACH C ON r.COACH_ID = C.ID
        WHERE C.NAME = ?
```

```sql
fetch join 

jpql: SELECT r 
       FROM reservation FETCH JOIN r.coach c 
       WHERE c.name =:coachName

->

sql: SELECT R.*, C.*
        FROM RESERVATION R INNER JOIN COACH C ON r.COACH_ID = C.ID
        WHERE C.NAME = ?
```

**JPQL의 DISTINCT 명령** 

- SQL에 DISTINCT를 추가하는 것은 물론이고 애플리케이션에서 한 번 더 중복을 제거한다.
- fetch join 사용 시 지연 로딩 없이 한 번에 참조 엔티티까지 조회하므로 중복이 생길 수 있다. 이 중복은 SQL의 distinct만으로는 중복이 제거되지 않고 애플리케이션의 distinct 명령으로만 제거된다. p378