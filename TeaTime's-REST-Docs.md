# Rest Docs 적용 방법

- 빌드 구성, 테스트 코드 설정은 해 둔 상태.  
참고: [https://docs.spring.io/spring-restdocs/docs/2.0.4.RELEASE/reference/html5/#getting-started-build-configuration](https://docs.spring.io/spring-restdocs/docs/2.0.4.RELEASE/reference/html5/#getting-started-build-configuration)

### 문서화 흐름 요약

- 테스트 코드에서 REST Assured 를 사용하여 문서화 할 서비스에 요청을 한다. 그러면 요청 및 결과 응답에 대한 documentation snippets이 생성된다.
    
    

### 문서화 방법 순서

! 티타임 프로젝트 기준으로 설명

### 1. 테스트코드에서 Restful 서비스를 호출한다.

```java
RestAssured.given(super.spec) // 1
								.log().all()
                .contentType(MediaType.APPLICATION_JSON_VALUE)
                .filter(document("find-all-coaches", responseFields( //2
                        fieldWithPath("[].id").description("id"), //3
                        fieldWithPath("[].name").description("이름"),
                        fieldWithPath("[].description").description("소개"),
                        fieldWithPath("[].image").description("이미지")
                )))
                .when().get("/api/coaches")
                .then().log().all()
                .extract();
```

`1번` : 각 AcceptanceTest의 부모 클래스인 AcceptanceTest의 @Before 메서드에서 초기화 된 사양을 적용하게 한다.

`2번` : 문서화 시킨 snippet을 이름 `find-all-coaches`로 하여 설정되어 있는 디렉토리 하위에 생성하게 한다.

`3번` : 요청과 응답 페이로드에 대해서 좀 더 자세히 문서화 하기 위해 필드를 문서화 시킨다. ([]는 배열을 참조한다. 자세한 내용은 하위 링크 참고)

```jsx
//fieldWithPath에 대해서 추가적인 프로젝트 외 예시
{
	"contact": {
		"name": "Jane Doe",
		"email": "jane.doe@example.com"
	}
}
```

```java
//위의 Json 형식을 문서화 하려면
RestAssured.given(this.spec).accept("application/json")
	.filter(document("user", responseFields( 
			fieldWithPath("contact.name").description("The user's name"), 
			fieldWithPath("contact.email").description("The user's email address")))) 
	.when().get("/user/5")
	.then().assertThat().statusCode(is(200));
```

- 다양한 JSON 필드 경로를 문서화 하고 싶다면 [https://docs.spring.io/spring-restdocs/docs/2.0.4.RELEASE/reference/html5/#documenting-your-api-request-response-payloads-fields-json](https://docs.spring.io/spring-restdocs/docs/2.0.4.RELEASE/reference/html5/#documenting-your-api-request-response-payloads-fields-json) 참고

### 2. 테스트 성공 시 snippets가 생성 된다.

![Untitled (1)](https://user-images.githubusercontent.com/60432062/181266480-b96703e6-8269-41e1-a7d8-afa604e1da8f.png)

테스트가 성공 할 시 `build/generated-snippets` 디렉토리에 snippets가 생성됩니다.

### 3. snippets를 활용하자.

현재 설정에 따라 `src/docs/asciidoc` 디렉토리 안에 있는 api.adoc 파일에서 생성된 스니펫을 가져다 쓸 수 있다.

```java
include::{snippets}/find-all-coaches/http-request.adoc[]
```

예시처럼 작성하면 `find-all-coaches` 로 이름을 지정했던 테스트코드의 request 문서를 가져올 수 있다.

더 많은 활용 방법을 알고싶다면 [https://docs.spring.io/spring-restdocs/docs/2.0.4.RELEASE/reference/html5/#working-with-asciidoctor-including-snippets](https://docs.spring.io/spring-restdocs/docs/2.0.4.RELEASE/reference/html5/#working-with-asciidoctor-including-snippets) 참고

### 4. 빌드 시 설정에 의해 src/main/resources안에 static/docs/api.html이 생성 된다.

### 5. 주소/docs/api.html 접속 시 문서를 확인 가능하다.