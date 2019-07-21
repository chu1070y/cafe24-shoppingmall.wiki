
# 백엔드 개발과정-1(회원, 상품, 카테고리 API)

## 작업 계획

- API 개발과 문서작성을 병행한다.
- Request 방식은 GET, POST만 사용한다. GET은 parameter로, POST는 Body로 데이터를 전송한다.
- 하나의 기능을 가진 API 한 개를 개발한 뒤 해당 API 문서작성을 시작한다.
- 실제동작코드는 유의미한 코드가 있는 클래스만을 명시했다.
- 하나의 목차 API가 끝나면 해당 목차에 대한 코멘트를 작성한다.


|API목록|url| 예상<br>일정	| 예상<br>시간	| 개발<br>일정	| 개발<br>시간	| 작업<br>결과서| 코멘트|
|--------|-------|----|-----------|----|---------|---|---|
|**회원 API**||||||[링크](#회원-API)|[링크](#회원-API)
|아이디<br>체크| api/user/checkId| 07.16	| 30분	| 07.16	| 10분	| [링크](#1-사용자-아이디-체크)|(2주차)|
|회원가입| api/user/join| 07.16	|40분| 07.16	|10분| [링크](#2-사용자-회원가입)|(2주차)|
|로그인| api/user/login| 07.16|30분| 07.16|10분| [링크](#3-사용자-로그인)|(2주차)|
|회원정보<br>조회| api/user/read| 07.16		|30분	| 07.16		| 70분	| [링크](#4-회원정보-조회)|
|회원정보<br>수정| api/user/update| 07.16		| 30분	| 07.16		| 40분	| [링크](#5-회원정보-수정)|
|회원정보<br>삭제| api/user/delete| 07.16		| 30분	| 07.16		| 30분	| [링크](#6-회원정보-삭제)|
|회원정보<br>리스트| api/user/list| 07.16		| 30분	| 07.16		| 30분	| [링크](#7-회원정보-리스트)|
|**상품 API**||||||[링크](#상품-API)|[링크](#상품-API)
|상품 등록| api/product/add| 07.16		| 60분	| 07.16<br/>07.17<br/>07.21| 180분	| [링크](#1-상품-등록)|
|상품 리스트| api/product/list| 07.17		| 40분	| 07.17		| 50분	| [링크](#2-상품-리스트)|
|특정 상품 조회| api/product/{no}| 07.17| 40분	| 07.17		| 120분	| [링크](#3-특정-상품-조회)|
|상품 수정| api/product/update| 07.18		| 50분	| 07.18		| 80분	| [링크](#4-상품-수정)|
|상품 삭제| api/product/delete| 07.18		| 50분	| 07.18		| 80분	| [링크](#5-상품-삭제)|
|**카테고리 API**||||||[링크](#)|[링크](#)
|카테고리<br>등록| api/category/add| 07.19		| 50분	| 07.19		| 60분	| [링크](#1-카테고리-등록)|
|카테고리<br>리스트| api/category/list| 07.19		| 40분	| 07.19		| 20분	| [링크](#2-카테고리-리스트)|
|카테고리<br>수정| api/category/update| 07.19		| 40분	| 07.19		| 60분	| [링크](#3-카테고리-수정)|
|카테고리<br>삭제| api/category/delete| 07.19		| 40분	| 07.19		| 60분	| [링크](#4-카테고리-삭제)|
|___________|___________|_____|_____|_____|_______|_____|_____|
<hr/>

## 공통사항

**Response**

|파라미터|이름|비고|
|-------|----|---|
|result|성공여부|success or fail|
|message|메시지|실패시 원인 메시지 송신|
|data|데이터|성공시 요청 데이터 송신|

- Response가 **Bad Request**인 경우: API 송신 데이터 입력 형식 오류 **(ex) 유효성 검사)**
- Response는 **200 OK** 이지만 **result가 Fail인 경우**: DB 또는 서버 로직 오류 **(ex) Exception or DB 연결 실패)**

<hr/>

## 회원 API

#### 코멘트

- 2주차에 미리 해놓은 코드를 그대로 사용하였기에 회원 API 개발예상시간은 실제 개발시간보다 짧았다.
- 문서화 작업시간이 개발시간보다 훨씬 많이 걸렸다. 어느정도 문서 틀이 잡힌 뒤로는 조금씩 빨라졌다.
- 회원정보 조회 API
  - 회원정보를 조회할 때 id가 아닌 no를 이용해 조회하려고 시도했다.
  - junit 테스트를 할 때, 먼저 회원가입을 하고 나오는 auto_increment 값을 가져와 변수에 저장한 뒤, 회원정보 조회 parameter로 넘기려고 시도했다.
  - 그러나, junit 테스트에서 response의 body에 있는 데이터를 검증하는 것은 가능했지만, 데이터를 빼와 변수에 저장하는 방법은 없었다.
  - 물론, 응답 전체를 가져와 parsing 한 뒤, 넘겨주는 방법이 있었지만 앞으로 주어진 시간과 앞으로 해야할 양을 고려하여 id로 대체하는 방법을 선택하였다.

### 1. 사용자 아이디 체크

**Request**

- GET api/user/checkId

|파라미터|이름|제한사항|필수|타입|
|-------|----|---|---|---|
|id|아이디|길이제한 4 ~ 18, 한글,특수문자 입력 불가|O|String|

**Response**

- 200: 성공
  - case1: 아이디 체크 결과 사용가능
  - case2: 아이디 중복
- 400: 실패
  - case3: 아이디 길이 4글자 미만
  - case4: 아이디 길이 18글자 초과
  - case5: 아이디 한글입력

**실제동작코드**

[UserController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/UserController.java)

```java
@Autowired
private UserService userService;

@GetMapping(value = "/checkId")
public ResponseEntity<JSONResult> checkId(
    @RequestParam("id") String id) {

      if(!Pattern.matches("^[a-zA-Z0-9]{4,18}$", id)){
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("아이디 입력형식 오류"));
      }

  return userService.checkId(id)==true?
      ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("중복")) :
        ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("사용가능"));
}
```

**TC Code**

[UserControllerTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/UserControllerTest.java)
```java
// 사용자 아이디 체크 Test Case 1. - 아이디 체크 결과 사용가능
@Test
public void checkIdTest1() throws Exception{
  checkId("chu1070y", status().isOk());
}

// 사용자 아이디 체크 Test Case 2. - 아이디 중복
@Test
public void checkIdTest2() throws Exception{
  Map<String, Object> map = new HashMap<String, Object>();
  map.put("id", "chu1070y");
  map.put("pw", "12345678z!");
  map.put("name", "chuchu");
  map.put("email", "aaaaa@naver.com");
  map.put("tel_phone", "010-1234-1234");

  registerMember(map, status().isOk());
  checkId("chu1070y", status().isOk());
}

// 사용자 아이디 체크 Test Case 3. - 아이디 길이 4글자 미만
@Test
public void checkIdTest3() throws Exception{
  checkId("chu", status().isBadRequest());
}

// 사용자 아이디 체크 Test Case 4. - 아이디 길이 18글자 초과
@Test
public void checkIdTest4() throws Exception{
  checkId("chu1234567891234567", status().isBadRequest());
}

// 사용자 아이디 체크 Test Case 5. - 아이디 한글입력
@Test
public void checkIdTest5() throws Exception{
  checkId("chu추추", status().isBadRequest());
}

/*
 * 테스트케이스에 사용될 함수들..
 */
public void checkId(String id, ResultMatcher rm) throws Exception{
  mockMvc
  .perform(get("/api/user/checkId")
  .param("id", id))
  .andDo(print())
  .andExpect(rm);
}
```

### 2. 사용자 회원가입

**Request**

- POST api/user/join

|파라미터    |이름| 제한사항    |필수|타입|
|---|---|---|---|---|
|id         |아이디|길이제한 4 ~ 18, 한글,특수문자 입력 불가|O|String|
|pw         |비밀번호|최소 8자리 길이에 숫자, 문자, 특수문자 각각 1개 이상 포함|O|String|
|name       |이름||O|String|
|addr       |주소||X|String|
|email      |이메일|@Email 어노테이션 사용(이메일 형식 검사)|O|String|
|tel_home   |일반전화|일반전화 형식 검사|X|String|
|tel_phone  |휴대전화|휴대전화 형식 검사|O|String|
|gender     |성별||X|String|
|birthdate  |생년월일||X|String|

**Response**

- 200: 성공
  - case1: 회원 정상 등록(성공)
- 400: 실패
  - case2: 아이디 길이 3미만
  - case3: 아이디 한글입력
  - case4: 비밀번호 특수문자 미포함
  - case5: 이름 길이 2미만
  - case6: 이메일 형식 오류
  - case7: 휴대폰 번호 형식 오류
  ```json
  {
  "result" : "fail",
  "message" : "tel_phone/오류발생",
  "data" : null
  }
  ```

**실제동작코드**

[UserController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/UserController.java)

```java
@Autowired
private UserService userService;

@PostMapping(value = "/registerMember")
public ResponseEntity<JSONResult> registerMember(
  @RequestBody @Valid UserVO vo,
  BindingResult result) {

// 아이디 중복 한번 더 체크
if(userService.checkId(vo.getId())) {
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("중복 아이디"));
}

// 유효성 검사 실패시
if(result.hasErrors()) {
  List<FieldError> list = result.getFieldErrors();
  String errorMsg = "";
  for(FieldError error : list) {
    errorMsg += error.getField() + "/";
  }
  errorMsg += "오류발생";
  return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(errorMsg));
}

UserVO userVO = userService.registerMember(vo);
return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("회원 등록 성공, User:" + userVO));
}
```

**TC Code**

[UserControllerTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/UserControllerTest.java)
```java
// 사용자 회원가입 Test Case 1. - 회원 정상 등록(성공)
@Test
public void registerMemberTest1() throws Exception{
  Map<String, Object> map = new HashMap<String, Object>();
  map.put("id", "chu1070y");
  map.put("pw", "12345678z!");
  map.put("name", "chuchu");
  map.put("email", "aaaaa@naver.com");
  map.put("tel_phone", "010-1234-1234");

  registerMember(map, status().isOk());
}

// 사용자 회원가입 Test Case 2. - 아이디 길이 3미만
@Test
public void registerMemberTest2() throws Exception{
  Map<String, Object> map = new HashMap<String, Object>();
  map.put("id", "chu");
  map.put("pw", "12345678z!");
  map.put("name", "chuchu");
  map.put("email", "aaaaa@naver.com");
  map.put("tel_phone", "010-1234-1234");

  registerMember(map, status().isBadRequest());
}

// 사용자 회원가입 Test Case 3. - 아이디 한글입력
@Test
public void registerMemberTest3() throws Exception{
  Map<String, Object> map = new HashMap<String, Object>();
  map.put("id", "chu추추");
  map.put("pw", "12345678z!");
  map.put("name", "chuchu");
  map.put("email", "aaaaa@naver.com");
  map.put("tel_phone", "010-1234-1234");

  registerMember(map, status().isBadRequest());
}

// 사용자 회원가입 Test Case 4. - 비밀번호 특수문자 미포함
@Test
public void registerMemberTest4() throws Exception{
  Map<String, Object> map = new HashMap<String, Object>();
  map.put("id", "chu1070y");
  map.put("pw", "12345678z");
  map.put("name", "chuchu");
  map.put("email", "aaaaa@naver.com");
  map.put("tel_phone", "010-1234-1234");

  registerMember(map, status().isBadRequest());
}

// 사용자 회원가입 Test Case 5. - 이름 길이 2미만
@Test
public void registerMemberTest5() throws Exception{
  Map<String, Object> map = new HashMap<String, Object>();
  map.put("id", "chuchu1070y");
  map.put("pw", "12345678z!");
  map.put("name", "추");
  map.put("email", "aaaaa@naver.com");
  map.put("tel_phone", "010-1234-1234");

  registerMember(map, status().isBadRequest());
}

// 사용자 회원가입 Test Case 6. - 이메일 형식 오류
@Test
public void registerMemberTest6() throws Exception{
  Map<String, Object> map = new HashMap<String, Object>();
  map.put("id", "chuchu1070y");
  map.put("pw", "12345678z!");
  map.put("name", "추연훈");
  map.put("email", "aaaaa@");
  map.put("tel_phone", "010-1234-1234");

  registerMember(map, status().isBadRequest());
}

// 사용자 회원가입 Test Case 7. - 휴대폰 번호 형식 오류
@Test
public void registerMemberTest7() throws Exception{
  Map<String, Object> map = new HashMap<String, Object>();
  map.put("id", "chuchu1070y");
  map.put("pw", "12345678z!");
  map.put("name", "추연훈");
  map.put("email", "aaaaa@naver.com");
  map.put("tel_phone", "010-1234-124");

  registerMember(map, status().isBadRequest());
}


/*
 * 테스트케이스에 사용될 함수들..
 */
 public void registerMember(Map<String, Object> map, ResultMatcher rm) throws Exception{
   ResultActions resultActions = mockMvc
       .perform(post("/api/user/registerMember")
       .contentType(MediaType.APPLICATION_JSON)
       .content(new Gson().toJson(map)));

   resultActions
     .andDo(print())
     .andExpect(rm);
 }
```



### 3. 사용자 로그인

**Request**

- POST api/user/login

|파라미터|이름|제한사항|필수|타입|
|-------|----|---|---|---|
|id|아이디||O|String|
|pw|패스워드||O|String|


**Response**

- 200: 성공
  - case1: 정상 로그인(성공)

  ```json
  {
  "result" : "success",
  "message" : null,
  "data" : {
    "no" : 25,
    "id" : "chu1070y",
    "pw" : null,
    "name" : "chuchu",
    "addr" : null,
    "email" : "aaaaa@naver.com",
    "tel_home" : null,
    "tel_phone" : "010-1234-1234",
    "point" : 0,
    "gender" : null,
    "birthdate" : null,
    "updatedate" : "2019-07-16 15:13:12.0",
    "regdate" : "2019-07-16 15:13:12.0",
    "status" : null
    }
  }
  ```
  - case2: 아이디 없음
  - case3: 비밀번호 틀림
  ```json
  {
  "result" : "success",
  "message" : null,
  "data" : "해당 정보와 일치하는 값이 없습니다."
  }
  ```

**실제동작코드**

[UserController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/UserController.java)

```java
@Autowired
private UserService userService;

@PostMapping("/login")
public ResponseEntity<JSONResult> login(@RequestBody LoginVO vo, BindingResult result) {
      UserVO uservo = userService.login(vo);

    return uservo != null ?
      ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(uservo)) :
        ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("해당 정보와 일치하는 값이 없습니다."));
}
```

**TC Code**

[UserControllerTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/UserControllerTest.java)
```java
// 사용자 로그인 Test Case 1. - 정상 로그인(성공)
@Test
public void userLoginTest1() throws Exception{
  // 사전에 회원등록해놓긔
  registerMemberTest1();

  Map<String, Object> map = new HashMap<String, Object>();
  map.put("id", "chu1070y");
  map.put("pw", "12345678z!");

  userLogin(map, status().isOk());
}

// 사용자 로그인 Test Case 2. - 아이디 없음
@Test
public void userLoginTest2() throws Exception{
  // 사전에 회원등록해놓긔
  registerMemberTest1();

  Map<String, Object> map = new HashMap<String, Object>();
  map.put("id", "chu10");
  map.put("pw", "12345678z!");

  userLogin(map, status().isOk());
}

// 사용자 로그인 Test Case 3. - 비밀번호 틀림
@Test
public void userLoginTest3() throws Exception{
  // 사전에 회원등록해놓긔
  registerMemberTest1();

  Map<String, Object> map = new HashMap<String, Object>();
  map.put("id", "chu1070y");
  map.put("pw", "123456zzz!");

  userLogin(map, status().isOk());
}
```

### 4. 회원정보 조회

**Request**

- GET api/user/read

|파라미터|이름|제한사항|필수|타입|
|-------|----|---|---|---|
|id|아이디||O|String|


**Response**

- 200: 성공
  - case1: 회원정보 조회(성공)

  ```json
  {
  "result" : "success",
  "message" : null,
  "data" : {
    "no" : 27,
    "id" : "chu1070y",
    "pw" : null,
    "name" : "chuchu",
    "addr" : null,
    "email" : "aaaaa@naver.com",
    "tel_home" : null,
    "tel_phone" : "010-1234-1234",
    "point" : 0,
    "gender" : null,
    "birthdate" : null,
    "updatedate" : "2019-07-16 15:23:47.0",
    "regdate" : "2019-07-16 15:23:47.0",
    "status" : null
    }
  }
  ```
- 400: 실패
  - case2: 해당 아이디 없음

  ```json
  {
    "result" : "fail",
    "message" : "회원 없음",
    "data" : null
  }
  ```

**실제동작코드**

[UserController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/UserController.java)

```java
@Autowired
private UserService userService;

@GetMapping("/read")
public ResponseEntity<JSONResult> readMember(@RequestParam("id") String id){
    UserVO vo = userService.getUser(id);

    return vo == null? ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("회원 없음")): ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(vo));
}
```

**TC Code**

[UserControllerTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/UserControllerTest.java)

```java
// 회원정보 조회 Test Case 1. - 회원정보 조회(성공)
@Test
public void userInfoReadTest1() throws Exception{
  // 사전에 회원등록해놓긔
  registerMemberTest1();

  userInfoRead("chu1070y", status().isOk());
}

// 회원정보 조회 Test Case 2. - 해당 아이디 없음
@Test
public void userInfoReadTest2() throws Exception{
  // 사전에 회원등록해놓긔
  registerMemberTest1();

  userInfoRead("aaaa", status().isBadRequest());
}

public void userInfoRead(String id, ResultMatcher rm) throws Exception {
  ResultActions resultActions = mockMvc
  .perform(get("/api/user/read")
  .param("id", id));

  resultActions
  .andDo(print())
  .andExpect(rm);
}
```


### 5. 회원정보 수정

**Request**

- POST api/user/update

|파라미터    |이름| 제한사항    |필수|타입|
|---|---|---|---|---|
|id         |아이디|길이제한 4 ~ 18, 한글,특수문자 입력 불가|O|String|
|pw         |비밀번호|최소 8자리 길이에 숫자, 문자, 특수문자 각각 1개 이상 포함|O|String|
|name       |이름||O|String|
|addr       |주소||X|String|
|email      |이메일|@Email 어노테이션 사용(이메일 형식 검사)|O|String|
|tel_home   |일반전화|일반전화 형식 검사|X|String|
|tel_phone  |휴대전화|휴대전화 형식 검사|O|String|
|gender     |성별||X|String|
|birthdate  |생년월일||X|String|

**Response**

- 200: 성공
  - case1: 회원정보 수정(성공)
- 400: 실패
  - case2: 비밀번호 문자 불포함, 이메일 형식 오류, 이름 길이 1글자

```json
{
  "result" : "fail",
  "message" : "pw/name/email/오류발생",
  "data" : null
}
```

**실제동작코드**

[UserController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/UserController.java)

```java
@Autowired
private UserService userService;

@PostMapping("/update")
public ResponseEntity<JSONResult> updateMember(@RequestBody @Valid UserVO vo, BindingResult result){
  // 유효성 검사 실패시
  if(result.hasErrors()) {
    List<FieldError> list = result.getFieldErrors();
    String errorMsg = "";
    for(FieldError error : list) {
      errorMsg += error.getField() + "/";
    }
    errorMsg += "오류발생";
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(errorMsg));
  }

  return userService.update(vo) ? ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("회원정보 수정 성공")) : ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("회원정보 수정 실패"));
}
```

**TC Code**

[UserControllerTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/UserControllerTest.java)

```java
// 회원정보 수정 Test Case 1. - 회원정보 수정(성공)
@Test
public void userInfoUpdateTest1() throws Exception{
  // 사전에 회원등록해놓긔
  registerMemberTest1();

  Map<String, Object> map = new HashMap<String, Object>();
  map.put("id", "chu1070y");
  map.put("pw", "12345678z!");
  map.put("name", "추추추");
  map.put("email", "chuchu@naver.com");
  map.put("tel_phone", "010-1234-1111");

  userInfoUpdate(map, status().isOk());
}

// 회원정보 수정 Test Case 2. - 비밀번호 문자 불포함, 이메일 형식 오류, 이름 길이 1글자
@Test
public void userInfoUpdateTest2() throws Exception{
  // 사전에 회원등록해놓긔
  registerMemberTest1();

  Map<String, Object> map = new HashMap<String, Object>();
  map.put("id", "chu1070y");
  map.put("pw", "12345678!");
  map.put("name", "추");
  map.put("email", "chuchu@");
  map.put("tel_phone", "010-1234-1111");

  userInfoUpdate(map, status().isBadRequest());
}


public void userInfoUpdate(Map<String, Object> map, ResultMatcher rm) throws Exception {
  ResultActions resultActions = mockMvc
      .perform(post("/api/user/update")
      .contentType(MediaType.APPLICATION_JSON)
      .content(new Gson().toJson(map)));

  resultActions
    .andDo(print())
    .andExpect(rm);
}
```


### 6. 회원정보 삭제

**Request**

- POST api/user/delete

|파라미터    |이름| 제한사항    |필수|타입|
|---|---|---|---|---|
|id         |아이디||O|String|


**Response**

- 200: 성공
  - case1: 회원정보 삭제(성공)
- 400: 실패
  - case2: 해당 회원 없음


**실제동작코드**

[UserController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/UserController.java)

```java
@Autowired
private UserService userService;

//회원정보 삭제
@PostMapping("/delete")
public ResponseEntity<JSONResult> deleteMember(@RequestBody String id){
  return userService.delete(id) ? ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("회원정보 삭제 성공")) : ResponseEntity.status(HttpStatus.OK).body(JSONResult.fail("해당 정보와 일치하는 회원이 없습니다."));
}
```

**TC Code**

[UserControllerTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/UserControllerTest.java)

```java
// 회원정보 수정 Test Case 1. - 회원정보 삭제(성공)
@Test
public void userInfoDeleteTest1() throws Exception{
  // 사전에 회원등록해놓긔
  registerMemberTest1();

  userInfoDelete("chu1070y", status().isOk());
}

// 회원정보 수정 Test Case 2. - 해당 회원 없음
@Test
public void userInfoDeleteTest2() throws Exception{
  // 사전에 회원등록해놓긔
  registerMemberTest1();

  userInfoDelete("chu1070", status().isOk());
}

public void userInfoDelete(String id, ResultMatcher rm) throws Exception {
  ResultActions resultActions = mockMvc
      .perform(post("/api/user/delete")
      .contentType(MediaType.APPLICATION_JSON)
      .content(new Gson().toJson(id)));

  resultActions
    .andDo(print())
    .andExpect(rm);
}
```


### 7. 회원정보 리스트

**Request**

- GET api/user/list

|파라미터    |이름| 제한사항    |필수|타입|
|---|---|---|---|---|
|page|페이지 번호||X|String|


**Response**

- 200: 성공
  - case1: 회원정보 리스트(성공)

```json
{
  "result" : "success",
  "message" : null,
  "data" : [ {
    "no" : 80,
    "id" : "chu1",
    "pw" : null,
    "name" : "chuchu",
    "addr" : null,
    "email" : "aaaaa@naver.com",
    "tel_home" : null,
    "tel_phone" : "010-1234-1234",
    "point" : 0,
    "gender" : null,
    "birthdate" : null,
    "updatedate" : "2019-07-16 19:46:08.0",
    "regdate" : "2019-07-16 19:46:08.0",
    "status" : "0"
  }, {
    "no" : 81,
    "id" : "chu2",
    "pw" : null,
    "name" : "chuchu",
    "addr" : null,
    "email" : "aaaaa@naver.com",
    "tel_home" : null,
    "tel_phone" : "010-1234-1234",
    "point" : 0,
    "gender" : null,
    "birthdate" : null,
    "updatedate" : "2019-07-16 19:46:08.0",
    "regdate" : "2019-07-16 19:46:08.0",
    "status" : "0"
  }]
}
```

**실제동작코드**

[UserController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/UserController.java)

```java
@Autowired
private UserService userService;

//회원정보 리스트
@GetMapping("/list")
public ResponseEntity<JSONResult> memberList(
    @ModelAttribute PageInfo page
    ){

  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(userService.userList(page)));
}
```

**TC Code**

[UserControllerTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/UserControllerTest.java)

```java
// 회원정보 리스트 Test Case 1. - 회원정보 리스트(성공)
@Test
public void userInfoListTest1() throws Exception{
  // 사전에 회원등록해놓긔
  registerMemberTest1("chu1");
  registerMemberTest1("chu2");
  registerMemberTest1("chu3");
  registerMemberTest1("chu4");
  registerMemberTest1("chu5");

  userInfoList("1", status().isOk());
}
// 많은 유저 만들긔
public void registerMemberTest1(String id) throws Exception{
  Map<String, Object> map = new HashMap<String, Object>();
  map.put("id", id);
  map.put("pw", "12345678z!");
  map.put("name", "chuchu");
  map.put("email", "aaaaa@naver.com");
  map.put("tel_phone", "010-1234-1234");

  registerMember(map, status().isOk());
}

// 회원정보 리스트
public void userInfoList(String page, ResultMatcher rm) throws Exception {
  mockMvc
  .perform(get("/api/user/list")
  .param("page", page))
  .andDo(print())
  .andExpect(rm);
}
```

<hr/>

## 상품 API

#### 코멘트

- 상품 API는 회원 API와 다르게 상품 이미지, 상품상세까지 고려하여 구현해야 해서 많은 시간이 소요되었다. 여러가지 시나리오를 생각해야 했었고 그에 따라 DB에 접근 방식이 다 닫라져야 하기 때문에 Test Case를 생각해 내는 것조차 시간이 예상보다 많이 걸렸다. 2주차에 작성한 코드에서 많은 부분을 수정하였고 eXERD도 바꾸면서 코드를 재수정하는 작업 또한 있었다.

- 상품 조회 리스트 TC: Test를 위해 상품 등록 후 생성되는 no값을 추출하기 위한 방법을 모색했고 직접 응답받은 메시지를 파싱하여 no를 추출하는 방법을 만들었다.

- 상품을 수정할 때, 상품상세 내용은 다시 삭제하고 넣을지 아니면 기존의 상품상세 내용을 수정을 할지 고민이 되었다. 새로운 옵션을 추가해 새로운 상품상세 정보가 들어올 경우 추가하고 기존에 있는 상품 상세 정보이면 수정하는 방식으로 결정했다. 반면에 상품 이미지 수정은 기존 이미지는 삭제하고 새로운 이미지 파일을 넣는다고 생각하고 코드를 구현했다. 왜냐하면 이미지 수정은 새로운 이미지를 추가하는 것 밖에 없기 때문이다.




### 1. 상품 등록

**Request**

- POST api/product/add

|파라미터|이름|제한사항|필수|타입|
|---|---|---|---|---|
|name|상품명|최소 2글자 이상|O|String|
|description|상품설명||X|String|
|price|가격||O|Integer|
|sale_price|할인가격||X|Integer|
|categ_high_no|상위 카테고리번호||X|Integer|
|categ_low_no|하위 카테고리번호||X|Integer|
|productDetailList|이미지 리스트|다음 표 참고|X|String|
|productImgList|이미지 리스트|다다음 표 참고|X|String|

**productDetailList**

|파라미터|이름|제한사항|필수|타입|
|---|---|---|---|---|
|option_code|옵션코드|ex) black/M/슬림핏|X|String|
|add_price  |추가가격||X|Integer|
|stock_num|재고개수||X|Integer|
|stock_avail|판매가능수량||X|Integer|
|stock_use|재고사용여부|'0' 또는 '1'|X|String|
|display|진열상태|'0' 또는 '1'|X|String|


**productImgList**

|파라미터|이름|제한사항|필수|타입|
|---|---|---|---|---|
|filename|파일명||X|String|
|extension|확장자||X|String|
|img_type|이미지종류||X|String|


**Response**

- 200: 성공
  - case1: 상품 정상 등록(성공)
  - case2: 상품 정상 등록(성공) - 이미지 없음, 재고 사용안함, 옵션 없음
- 400: 실패
  - case3: 상품상세 없음
  - case4: 상품명 미입력
  - case5: 가격 미입력



**실제동작코드**

[ProductController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/ProductController.java)

```java
@Autowired
ProductService productService;

// 상품 등록
@PostMapping("/add")
public ResponseEntity<JSONResult> addProduct(
    @RequestBody @Valid ProductVO productVO,
    BindingResult result) {

  // 가입 오류시 에러 출력
      if (result.hasErrors()) {
         List<ObjectError> list = result.getAllErrors();
         for (ObjectError error : list) {
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
         }
      }

  Integer checkVO = productService.insert(productVO);
  return checkVO != -1 ? ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("상품 정상 등록 no=" + checkVO)) : ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("상품 등록 실패"));
}
```

[ProductService.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/service/ProductService.java)

```java

@Autowired
private ProductDAO productDAO;

@Autowired
private ProductImgDAO productImgDAO;

@Autowired
private ProductDetailDAO productDetailDAO;

@Transactional
public Integer insert(ProductVO productVO) {

  // 상품상세 없이 요청왔을시 false값 리턴
  if (productVO.getProductDetailList() == null) {
    return -1;
  }

  // 상품 등록
  ProductVO vo = productDAO.insert(productVO);

  // 상품 상세 등록
  for(ProductDetailVO detailVO: vo.getProductDetailList()) {
    // 상품 등록 후 no 가져와 상품 상세 등록
    detailVO.setProduct_no(vo.getNo());
    productDetailDAO.insert(detailVO);
  }

  // 상품 이미지 등록
  if (vo.getProductImgList() != null) {
    for(ProductImgVO imgVO : vo.getProductImgList()) {
      // 상품 등록 후 no 가져와 상품 이미지 등록
      imgVO.setProduct_no(vo.getNo());
      productImgDAO.insert(imgVO);
    }
  }

  return vo.getNo();
}
```


**TC Code**

[ProductControllerTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/ProductControllerTest.java)

```java

	// 상품 등록 Test Case 1. - 상품 정상 등록(성공)
	@Test
	public void productAddTest1() throws Exception{
		ProductVO productVO = new ProductVO();
		productVO.setCode("P0000001");
		productVO.setName("빅뱅이론 티셔츠");
		productVO.setDescription("버징가~~~ ㅎㅎ");
		productVO.setPrice(15000);
		productVO.setSale_price(15000);

		// 이미지 넣기
		List<ProductImgVO> list1 = new ArrayList<ProductImgVO>();

		ProductImgVO productImgVO1 = new ProductImgVO();
		productImgVO1.setFilename("tshirts_img1");
		productImgVO1.setExtension(".png");
		productImgVO1.setImg_type("대표이미지");

		ProductImgVO productImgVO2 = new ProductImgVO();
		productImgVO2.setFilename("tshirts_img2");
		productImgVO2.setExtension(".png");
		productImgVO2.setImg_type("본문이미지");

		list1.add(productImgVO1);
		list1.add(productImgVO2);

		productVO.setProductImgList(list1);

		// 상품상세 넣기
		List<ProductDetailVO> list2 = new ArrayList<ProductDetailVO>();

		ProductDetailVO productDetailVO1 = new ProductDetailVO();
		productDetailVO1.setOption_code("쉘든용/black/100");
		productDetailVO1.setAdd_price(1000);
		productDetailVO1.setStock_use("1");
		productDetailVO1.setStock_num(100);
		productDetailVO1.setStock_avail(100);
		productDetailVO1.setDisplay("1");

		ProductDetailVO productDetailVO2 = new ProductDetailVO();
		productDetailVO2.setOption_code("레너드용/white/95");
		productDetailVO2.setAdd_price(500);
		productDetailVO2.setStock_use("0");
		productDetailVO2.setDisplay("1");

		list2.add(productDetailVO1);
		list2.add(productDetailVO2);

		productVO.setProductDetailList(list2);

		productAdd(productVO, status().isOk());
	}

	// 상품 등록 Test Case 2. - 상품 정상 등록(성공) - 이미지 없음, 재고 사용안함, 옵션 없음
	@Test
	public void productAddTest2() throws Exception{
		ProductVO productVO = new ProductVO();
		productVO.setCode("P0000001");
		productVO.setName("빅뱅이론 티셔츠");
		productVO.setDescription("버징가~~~ ㅎㅎ");
		productVO.setPrice(15000);
		productVO.setSale_price(15000);

		// 상품상세 넣기
		List<ProductDetailVO> list2 = new ArrayList<ProductDetailVO>();

		ProductDetailVO productDetailVO1 = new ProductDetailVO();
		productDetailVO1.setStock_use("0");
		productDetailVO1.setDisplay("1");

		list2.add(productDetailVO1);

		productVO.setProductDetailList(list2);

		productAdd(productVO, status().isOk());
	}

	// 상품 등록 Test Case 3. - 상품상세 없음
	@Test
	public void productAddTest3() throws Exception{
		ProductVO productVO = new ProductVO();
		productVO.setCode("P0000001");
		productVO.setName("빅뱅이론 티셔츠");
		productVO.setDescription("버징가~~~ ㅎㅎ");
		productVO.setPrice(15000);
		productVO.setSale_price(15000);

		productAdd(productVO, status().isBadRequest());
	}

	// 상품 등록 Test Case 4. - 상품명 미입력
		@Test
		public void productAddTest4() throws Exception{
			ProductVO productVO = new ProductVO();
			productVO.setCode("P0000001");
			productVO.setName("");
			productVO.setDescription("버징가~~~ ㅎㅎ");
			productVO.setPrice(15000);
			productVO.setSale_price(15000);

			productAdd(productVO, status().isBadRequest());
		}

	// 상품 등록 Test Case 5. - 가격 미입력
		@Test
		public void productAddTest5() throws Exception{
			ProductVO productVO = new ProductVO();
			productVO.setCode("P0000001");
			productVO.setName("빅뱅이론 티셔츠");
			productVO.setDescription("버징가~~~ ㅎㅎ");
			productVO.setSale_price(15000);

			productAdd(productVO, status().isBadRequest());
		}

	/*
	 * 테스트케이스에 사용될 함수들..
	 */
	// 상품 등록
	public void productAdd(ProductVO productVO, ResultMatcher rm) throws Exception{
		ResultActions resultActions = mockMvc
				.perform(post("/api/product/add")
				.contentType(MediaType.APPLICATION_JSON)
				.content(new Gson().toJson(productVO)));

		resultActions
			.andDo(print())
			.andExpect(rm);
	}
```



### 2. 상품 리스트

**Request**

- GET api/product/list

|파라미터|이름|제한사항|필수|타입|
|---|---|---|---|---|
|page|페이지번호|default=1|X|String|
|display|한번에 보여질 상품 개수|default=10|X|String|


**Response**

- 200: 성공
  - case1: 상품 리스트 조회(성공)

**Response-data-pageInfo** (for 페이징 처리)

|파라미터|이름|설명|타입|
|---|---|---|---|---|
|totalCount|전체 상품 개수||Integer|
|start|앞 페이지 상품 개수||Integer|
|totalPageCount|전체 페이지 개수||Integer|
|page|현재 페이지||Integer|
|nextPage|현재 페이지 번호||Integer|
|prevPage|이전 페이지 번호||Integer|
|display|페이지당 상품 개수||Integer|
|kwd|키워드|여기서는 사용 X|Integer|

**Response-data-productList** (상품 리스트)

|파라미터|이름|설명|타입|
|---|---|---|---|
|no|상품번호||Integer|
|code|상품코드||Integer|
|name|상품명||Integer|
|description|상품설명||Integer|
|price|가격||Integer|
|sale_price|세일가격||Integer|
|del|삭제여부|여기서는 사용X|Integer|
|categ_high_no|상위 카테고리번호||Integer|
|categ_low_no|하위 카테고리번호||Integer|
|productDetailList|상품상세 리스트|여기서는 사용X|Integer|
|productImgList|상품이미지 리스트||Integer|

**Response-data-productList-productImgList** (상품 이미지 리스트)

|파라미터|이름|설명|타입|
|---|---|---|---|
|product_img_no|상품이미지 번호||Integer|
|product_no|상품번호||Integer|
|filename|파일명||String|
|extension|확장자||String|
|img_type|이미지종류||String|

```json
{
  "result" : "success",
  "message" : null,
  "data" : {
    "pageInfo" : {
      "totalCount" : 20,
      "start" : 0,
      "totalPageCount" : 4,
      "page" : 1,
      "nextPage" : 6,
      "prevPage" : 0,
      "display" : 5,
      "kwd" : ""
    },
    "productList" : [ {
      "no" : 111,
      "code" : "P0000001",
      "name" : "빅뱅이론 티셔츠19",
      "description" : "버징가~~~ ㅎㅎ",
      "price" : 15000,
      "sale_price" : 15000,
      "del" : "0",
      "categ_high_no" : null,
      "categ_low_no" : null,
      "productDetailList" : null,
      "productImgList" : [ {
        "product_img_no" : 51,
        "product_no" : 111,
        "filename" : "tshirts_img1",
        "extension" : ".png",
        "img_type" : "대표이미지"
      }, {
        "product_img_no" : 52,
        "product_no" : 111,
        "filename" : "tshirts_img2",
        "extension" : ".png",
        "img_type" : "본문이미지"
      } ]
    },
    ...
    , {
      "no" : 107,
      "code" : "P0000001",
      "name" : "빅뱅이론 티셔츠15",
      "description" : "버징가~~~ ㅎㅎ",
      "price" : 15000,
      "sale_price" : 15000,
      "del" : "0",
      "categ_high_no" : null,
      "categ_low_no" : null,
      "productDetailList" : null,
      "productImgList" : [ {
        "product_img_no" : 43,
        "product_no" : 107,
        "filename" : "tshirts_img1",
        "extension" : ".png",
        "img_type" : "대표이미지"
      }, {
        "product_img_no" : 44,
        "product_no" : 107,
        "filename" : "tshirts_img2",
        "extension" : ".png",
        "img_type" : "본문이미지"
      } ]
    } ]
  }
}
```

**실제동작코드**

[ProductController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/ProductController.java)

```java
@Autowired
ProductService productService;

// 상품 리스트 조회
@GetMapping("/list")
public ResponseEntity<JSONResult> list(@ModelAttribute PageInfo pageInfo) {
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(productService.getList(pageInfo)));
}
```

[ProductService.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/service/ProductService.java)

```java
@Autowired
private ProductDAO productDAO;

@Autowired
private ProductImgDAO productImgDAO;

@Autowired
private ProductDetailDAO productDetailDAO;

@Transactional
public Map<String, Object> getList(PageInfo pageInfo) {
  Integer cnt = productDAO.totalCount();

  pageInfo.setTotalCount(cnt);

  List<ProductVO> productList = productDAO.getList(pageInfo);

  for (ProductVO vo : productList) {
    List<ProductImgVO> imgList = productImgDAO.getImgs(vo.getNo());
    vo.setProductImgList(imgList);
  }

  Map<String, Object> map = new HashMap<String, Object>();
  map.put("pageInfo", pageInfo);
  map.put("productList", productList);

  return map;
}
```


**TC Code**

[ProductControllerTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/ProductControllerTest.java)

```java
// 상품 리스트 조회 Test Case 1. - 상품 리스트 조회(성공)
@Test
public void productListTest() throws Exception {
  PageInfo pageInfo = new PageInfo();
  pageInfo.setPage(1);
  pageInfo.setDisplay(5);

  for(int i = 0; i < 20; i++) {
    productAddTest1("빅뱅이론 티셔츠" + i);
  }

  productList(pageInfo, status().isOk());
}

// 상품 리스트
public void productList(PageInfo pageinfo, ResultMatcher rm) throws Exception {
  mockMvc.perform(get("/api/product/list")
      .param("page", pageinfo.getPage().toString())
      .param("display", pageinfo.getDisplay().toString()))
  .andDo(print()).andExpect(rm);
}
// 상품 리스트전 상품 등록
public String productAddTest1(String name) throws Exception{
  ProductVO productVO = new ProductVO();
  productVO.setCode("P0000001");
  productVO.setName(name);
  productVO.setDescription("버징가~~~ ㅎㅎ");
  productVO.setPrice(15000);
  productVO.setSale_price(15000);

  // 이미지 넣기
  List<ProductImgVO> list1 = new ArrayList<ProductImgVO>();

  ProductImgVO productImgVO1 = new ProductImgVO();
  productImgVO1.setFilename("tshirts_img1");
  productImgVO1.setExtension(".png");
  productImgVO1.setImg_type("대표이미지");

  ProductImgVO productImgVO2 = new ProductImgVO();
  productImgVO2.setFilename("tshirts_img2");
  productImgVO2.setExtension(".png");
  productImgVO2.setImg_type("본문이미지");

  list1.add(productImgVO1);
  list1.add(productImgVO2);

  productVO.setProductImgList(list1);

  // 상품상세 넣기
  List<ProductDetailVO> list2 = new ArrayList<ProductDetailVO>();

  ProductDetailVO productDetailVO1 = new ProductDetailVO();
  productDetailVO1.setStock_use("0");
  productDetailVO1.setDisplay("1");

  list2.add(productDetailVO1);

  productVO.setProductDetailList(list2);

  return productAddGetNo(productVO, status().isOk());
}
```


### 3. 특정 상품 조회

**Request**

- GET api/product/{no}
  - no: 상품번호


**Response**

- 200: 성공
  - case1: 상품 리스트 조회(성공)

```java
{
  "result" : "success",
  "message" : null,
  "data" : {
    "no" : 120,
    "code" : "P0000001",
    "name" : "빅뱅이론 티셔츠z",
    "description" : "버징가~~~ ㅎㅎ",
    "price" : 15000,
    "sale_price" : 15000,
    "del" : "0",
    "categ_high_no" : null,
    "categ_low_no" : null,
    "productDetailList" : [ {
      "product_detail_no" : 124,
      "product_no" : 120,
      "option_code" : null,
      "add_price" : 0,
      "stock_num" : null,
      "stock_avail" : null,
      "stock_use" : "0",
      "display" : "1",
      "detail_del" : "0"
    } ],
    "productImgList" : [ {
      "product_img_no" : 69,
      "product_no" : 120,
      "filename" : "tshirts_img1",
      "extension" : ".png",
      "img_type" : "대표이미지"
    }, {
      "product_img_no" : 70,
      "product_no" : 120,
      "filename" : "tshirts_img2",
      "extension" : ".png",
      "img_type" : "본문이미지"
    } ]
  }
}
```

- 400: 실패
  - case2: 잘못된 상품번호


**실제동작코드**

[ProductController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/ProductController.java)

```java
// 특정 상품 정보 조회
@GetMapping("/{no}")
public ResponseEntity<JSONResult> productRead(@PathVariable("no") Integer no) {		
  ProductVO vo = productService.getProduct(no);

  if(vo == null) {
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("해당 no에 대한 상품이 없습니다."));
  }

  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(vo));
}
```

[ProductService.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/service/ProductService.java)

```java
@Autowired
private ProductDAO productDAO;

@Autowired
private ProductImgDAO productImgDAO;

@Autowired
private ProductDetailDAO productDetailDAO;

@Transactional
public ProductVO getProduct(Integer no) {
  ProductVO vo = productDAO.getProduct(no);

  if(vo==null) { return null;}

  vo.setProductImgList(productImgDAO.getImgs(no));
  vo.setProductDetailList(productDetailDAO.getDetails(no));

  return vo;
}
```



**TC Code**

[ProductControllerTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/ProductControllerTest.java)

```java
// 특정 상품 정보 조회 Test Case 1. - 특정 상품 정보 조회(성공)
@Test
public void productReadTest1() throws Exception {
  String no = productAddTest1("빅뱅이론 티셔츠z");
  productRead(no, status().isOk());
}

// 특정 상품 정보 조회 Test Case 2. - 잘못된 상품번호
@Test
public void productReadTest2() throws Exception {
  productRead("-1", status().isBadRequest());
}

/*
 * 테스트케이스에 사용될 함수들..
 */
// 특정 상품 조회
public void productRead(String no, ResultMatcher rm) throws Exception {
  mockMvc.perform(get("/api/product/" + no))
  .andDo(print()).andExpect(rm);
}

// 상품 리스트전 상품 등록
public String productAddTest1(String name) throws Exception{
  ProductVO productVO = new ProductVO();
  productVO.setCode("P0000001");
  productVO.setName(name);
  productVO.setDescription("버징가~~~ ㅎㅎ");
  productVO.setPrice(15000);
  productVO.setSale_price(15000);

  // 이미지 넣기
  List<ProductImgVO> list1 = new ArrayList<ProductImgVO>();

  ProductImgVO productImgVO1 = new ProductImgVO();
  productImgVO1.setFilename("tshirts_img1");
  productImgVO1.setExtension(".png");
  productImgVO1.setImg_type("대표이미지");

  ProductImgVO productImgVO2 = new ProductImgVO();
  productImgVO2.setFilename("tshirts_img2");
  productImgVO2.setExtension(".png");
  productImgVO2.setImg_type("본문이미지");

  list1.add(productImgVO1);
  list1.add(productImgVO2);

  productVO.setProductImgList(list1);

  // 상품상세 넣기
  List<ProductDetailVO> list2 = new ArrayList<ProductDetailVO>();

  ProductDetailVO productDetailVO1 = new ProductDetailVO();
  productDetailVO1.setStock_use("0");
  productDetailVO1.setDisplay("1");

  list2.add(productDetailVO1);

  productVO.setProductDetailList(list2);

  return productAddGetNo(productVO, status().isOk());
}
// 상품 등록
public String productAddGetNo(ProductVO productVO, ResultMatcher rm) throws Exception{
  ResultActions resultActions = mockMvc
      .perform(post("/api/product/add")
      .contentType(MediaType.APPLICATION_JSON)
      .content(new Gson().toJson(productVO)));

  resultActions
    .andDo(print())
    .andExpect(rm);

  return parsingNo(resultActions.andReturn().getResponse().getContentAsString());
}
```

[TemplateTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/TemplateTest.java)

```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(classes= {TestAppConfig.class, TestWebConfig.class})
@WebAppConfiguration
public class TemplateTest {
	protected MockMvc mockMvc;

	@Autowired
	protected WebApplicationContext webApplicationContext;

	@Autowired
	protected UserService userService;

	@Autowired
	protected ProductService productService;

	@Before
	public void setup() {
		mockMvc = MockMvcBuilders
				.webAppContextSetup(webApplicationContext)
				.build();
	}

	public String parsingNo(String text) {

		Integer idx1 = text.lastIndexOf("<no>") + 4;
		Integer idx2 = text.lastIndexOf("<no/>");

		return text.substring(idx1,idx2);
	}
}
```


### 4. 상품 수정

**Request**

- POST api/product/update

|파라미터|이름|제한사항|필수|타입|
|---|---|---|---|---|
|no|상품번호||O|Integer|
|name|상품명|최소 2글자 이상|O|String|
|description|상품설명||X|String|
|price|가격||O|Integer|
|sale_price|할인가격||X|Integer|
|categ_high_no|상위 카테고리번호||X|Integer|
|categ_low_no|하위 카테고리번호||X|Integer|
|productDetailList|이미지 리스트|다음 표 참고|X|String|
|productImgList|이미지 리스트|다다음 표 참고|X|String|

**productDetailList**

|파라미터|이름|제한사항|필수|타입|
|---|---|---|---|---|
|product_detail_no|상품상세번호||X|String|
|product_no|상품번호||X|String|
|option_code|옵션코드|ex) black/M/슬림핏|X|String|
|add_price  |추가가격||X|Integer|
|stock_num|재고개수||X|Integer|
|stock_avail|판매가능수량||X|Integer|
|stock_use|재고사용여부|'0' 또는 '1'|X|String|
|display|진열상태|'0' 또는 '1'|X|String|


**productImgList**

|파라미터|이름|제한사항|필수|타입|
|---|---|---|---|---|
|product_no|상품번호||X|String|
|filename|파일명||X|String|
|extension|확장자||X|String|
|img_type|이미지종류||X|String|


**Response**

- 200: 성공
  - case1: 상품 수정(성공) + 이미지 + 상품상세
  - case2: 상품 수정(성공) + 이미지 미포함
- 400: 실패
  - case3: 상품상세 미포함


**실제동작코드**

[ProductController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/ProductController.java)

```java
@Autowired
ProductService productService;

// 상품 수정
@PostMapping("/update")
public ResponseEntity<JSONResult> updateProduct(
    @RequestBody @Valid ProductVO productVO,
    BindingResult result) {

  // 가입 오류시 에러 출력
      if (result.hasErrors()) {
         List<ObjectError> list = result.getAllErrors();
         for (ObjectError error : list) {
            return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
         }
      }

  Boolean checkVO = productService.update(productVO);
  return checkVO ? ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("상품 정상 수정")) : ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("상품 수정 실패"));
}
```

[ProductService.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/service/ProductService.java)

```java
// 상품 수정
@Transactional
public Boolean update(ProductVO productVO){
  // 상품상세 없이 요청왔을시 false값 리턴
  if (productVO.getProductDetailList() == null) {
    return false;
  }

  // 상품번호 없을 시 false값 리턴
  Integer no = productVO.getNo();
  if(no == null) {
    return false;
  }

  // 상품 수정
  productDAO.update(productVO);

  // 상품 상세 수정
  for(ProductDetailVO detailVO: productVO.getProductDetailList()) {

    // 새로운 상품 상세 정보를 추가했을 경우
    if (detailVO.getProduct_detail_no() == null) {
      detailVO.setProduct_no(no);
      productDetailDAO.updateDel(no);
      productDetailDAO.insert(detailVO);
      continue;
    }

    // 기존 상품 상세 정보를 삭제한 경우
    if (detailVO.getDetail_del() == "1") {
      productDetailDAO.updateDetailDel(no);
      continue;
    }

    // 기존 상품 상세 정보를 수정한 경우
    productDetailDAO.update(detailVO);		
  }

  // 상품 이미지 수정
  if (productVO.getProductImgList() != null) {
    for(ProductImgVO imgVO: productVO.getProductImgList()) {
      imgVO.setProduct_no(no);
      productImgDAO.deleteByNo(no);
      productImgDAO.insert(imgVO);
    }
  }
  return true;
}
```

**TC Code**

[ProductControllerTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/ProductControllerTest.java)

```java
// 상품 수정 Test Case 1. - 상품 수정(성공) + 이미지 + 상품상세
	@Test
	public void productUpdateTest1() throws Exception {
		String no = productAddTest1("빅뱅이론 티셔츠xyz");

		ProductVO productVO = new ProductVO();
		productVO.setNo(Integer.parseInt(no));
		productVO.setName("빅뱅이론 티셔츠xxxxxxxxx");
		productVO.setDescription("맘마미아----------");
		productVO.setPrice(25000);
		productVO.setSale_price(20000);
		productVO.setShow_product("1");

		// 이미지 넣기
		List<ProductImgVO> list1 = new ArrayList<ProductImgVO>();

		ProductImgVO productImgVO1 = new ProductImgVO();
		productImgVO1.setFilename("tshirts_img1");
		productImgVO1.setExtension(".png");
		productImgVO1.setImg_type("대표이미지");

		ProductImgVO productImgVO2 = new ProductImgVO();
		productImgVO2.setFilename("tshirts_img2");
		productImgVO2.setExtension(".png");
		productImgVO2.setImg_type("본문이미지");

		list1.add(productImgVO1);
		list1.add(productImgVO2);

		productVO.setProductImgList(list1);

		// 상품상세 넣기
		List<ProductDetailVO> list2 = new ArrayList<ProductDetailVO>();

		ProductDetailVO productDetailVO1 = new ProductDetailVO();
		productDetailVO1.setOption_code("쉘든용/black/100");
		productDetailVO1.setAdd_price(1000);
		productDetailVO1.setStock_use("1");
		productDetailVO1.setStock_num(100);
		productDetailVO1.setStock_avail(100);

		ProductDetailVO productDetailVO2 = new ProductDetailVO();
		productDetailVO2.setOption_code("레너드용/white/95");
		productDetailVO2.setAdd_price(500);
		productDetailVO2.setStock_use("0");

		list2.add(productDetailVO1);
		list2.add(productDetailVO2);

		productVO.setProductDetailList(list2);

		productUpdate(productVO, status().isOk());
	}

	// 상품 수정 Test Case 2. - 상품 수정(성공) + 이미지 미포함
	@Test
	public void productUpdateTest2() throws Exception {
		String no = productAddTest1("빅뱅이론 티셔츠xyz");

		ProductVO productVO = new ProductVO();
		productVO.setNo(Integer.parseInt(no));
		productVO.setName("빅뱅이론 티셔츠xxxxxxxxx");
		productVO.setDescription("맘마미아----------");
		productVO.setPrice(25000);
		productVO.setSale_price(20000);
		productVO.setShow_product("1");

		// 상품상세 넣기
		List<ProductDetailVO> list2 = new ArrayList<ProductDetailVO>();

		ProductDetailVO productDetailVO1 = new ProductDetailVO();
		productDetailVO1.setOption_code("쉘든용/black/100");
		productDetailVO1.setAdd_price(1000);
		productDetailVO1.setStock_use("1");
		productDetailVO1.setStock_num(100);
		productDetailVO1.setStock_avail(100);

		ProductDetailVO productDetailVO2 = new ProductDetailVO();
		productDetailVO2.setOption_code("레너드용/white/95");
		productDetailVO2.setAdd_price(500);
		productDetailVO2.setStock_use("0");

		list2.add(productDetailVO1);
		list2.add(productDetailVO2);

		productVO.setProductDetailList(list2);

		productUpdate(productVO, status().isOk());
	}

	// 상품 수정 Test Case 3. - 상품상세 미포함
	@Test
	public void productUpdateTest3() throws Exception {
		String no = productAddTest1("빅뱅이론 티셔츠xyz");

		ProductVO productVO = new ProductVO();
		productVO.setNo(Integer.parseInt(no));
		productVO.setName("빅뱅이론 티셔츠xxxxxxxxx");
		productVO.setDescription("맘마미아----------");
		productVO.setPrice(25000);
		productVO.setSale_price(20000);
		productVO.setShow_product("1");

		// 이미지 넣기
		List<ProductImgVO> list1 = new ArrayList<ProductImgVO>();

		ProductImgVO productImgVO1 = new ProductImgVO();
		productImgVO1.setFilename("tshirts_img1");
		productImgVO1.setExtension(".png");
		productImgVO1.setImg_type("대표이미지");

		ProductImgVO productImgVO2 = new ProductImgVO();
		productImgVO2.setFilename("tshirts_img2");
		productImgVO2.setExtension(".png");
		productImgVO2.setImg_type("본문이미지");

		list1.add(productImgVO1);
		list1.add(productImgVO2);

		productVO.setProductImgList(list1);

		productUpdate(productVO, status().isBadRequest());
	}

  // 상품 수정
	public void productUpdate(ProductVO productVO, ResultMatcher rm) throws Exception{
		ResultActions resultActions = mockMvc
				.perform(post("/api/product/update")
				.contentType(MediaType.APPLICATION_JSON)
				.content(new Gson().toJson(productVO)));

		resultActions
			.andDo(print())
			.andExpect(rm);
	}
```

### 5. 상품 삭제

**Request**

- POST api/product/delete

|파라미터|이름|제한사항|필수|타입|
|-------|----|---|---|---|
|no|아이디||O|Integer|

**Response**

- 200: 성공
  - case1: 상품 삭제(성공)
- 400: 실패
  - case2: 숫자 아닌 값 입력
  - case3: 상품번호 없이 삭제 호출

**실제동작코드**

[ProductController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/ProductController.java)

```java
// 상품 삭제
@PostMapping("/delete")
public ResponseEntity<JSONResult> deleteProduct(@RequestBody String no) {
  Integer productNo;

  try {
    productNo = Integer.parseInt(no);
  }
  catch(NumberFormatException e) {
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("상품 삭제 실패"));
  }

  Boolean checkVO = productService.delete(productNo);
  return checkVO ? ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("상품 정상 삭제")) : ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("상품 삭제 실패"));
}
```

[ProductService.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/service/ProductService.java)

```java
// 상품 삭제
@Transactional
public Boolean delete(Integer no) {

  productDAO.updateDel(no);
  productDetailDAO.updateDel(no);
  productImgDAO.deleteByNo(no);

  return true;
}
```

**TC Code**

[ProductControllerTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/ProductControllerTest.java)

```java
// 상품 삭제 Test Case 1. - 상품 삭제(성공)
@Test
public void productDeleteTest1() throws Exception {
  String no = productAddTest1("빅뱅이론 티셔츠8282");
  productDelete(no, status().isOk());
}

// 상품 삭제 Test Case 2. - 숫자 아닌 값 입력
@Test
public void productDeleteTest2() throws Exception {
  productDelete("가나", status().isBadRequest());
}

// 상품 삭제 Test Case 3. - 상품번호 없이 삭제 호출
@Test
public void productDeleteTest3() throws Exception {
  productDelete("", status().isBadRequest());
}

// 상품 삭제
public void productDelete(String no, ResultMatcher rm) throws Exception{
  ResultActions resultActions = mockMvc
      .perform(post("/api/product/delete")
      .contentType(MediaType.APPLICATION_JSON)
      .content(new Gson().toJson(no)));

  resultActions
    .andDo(print())
    .andExpect(rm);
}
```


<hr/>

## 카테고리 API

#### 코멘트

- 카테고리 API를 구현하면서 eXERD 설계를 자주 바꿨다. 처음에는 대분류 카테고리 번호 하나만 남겨주면 하위 카테고리 번호를 DB를 통해서 얻고 하위 카테고리도 모두 삭제하는 방식으로 진행하려 했다. 그러나 DB 설계상 하위 카테고리 번호 모두를 갖고 오는것이 비효율적으로 보였고 DB 설계가 하위 카테고리를 쉽게 가져오고 처리할 수 있도록 변경했다. 그러나 실제 쇼핑몰에서는 상품에 접근하는 카테고리 번호가 하나라는 것을 보았고 다시 원래 DB 설계로 돌아오는 대신, API 호출을 frontend에서 여러번 호출하는 방식으로 결정하였다.


### 1. 카테고리 등록

**Request**

- POST api/category/add

|파라미터|이름|제한사항|필수|타입|
|---|---|---|---|---|
|category_name|카테고리 이름||O|String|
|category_high_no|상위 카테고리번호|미입력시 대분류로 들어감|X|Integer|

**Response**

- 200: 성공
  - case1: 카테고리 등록 (성공) - 대분류 카테고리 추가
  - case2: 카테고리 등록 (성공) - 대분류, 중분류 카테고리 추가
  - case3: 카테고리 등록 (성공) - 대분류, 중분류, 소분류 카테고리 추가
- 400: 실패
  - case4: 카테고리 이름 미입력
  - case5: 카테고리 이름 빈칸만 입력

**실제동작코드**

[CategoryController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/CategoryController.java)

```java
// 카테고리 등록
@PostMapping("add")
public ResponseEntity<JSONResult> categoryAdd(@RequestBody CategoryVO vo) {

  if (vo.getCategory_name() == null || vo.getCategory_name().trim().length() == 0) {
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("카테고리 이름 필수"));
  }

  Integer check = categoryService.insert(vo);

  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("카테고리 추가 성공 <no>" + check + "</no>"));
}
```

**TC Code**

[CategoryControllerTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/CategoryControllerTest.java)

```java
// 카테고리 등록 Test Case 1. - 카테고리 등록 (성공) - 대분류 카테고리 추가
@Test
public void checkIdTest1() throws Exception{
  categoryAdd("상의", null, status().isOk());
}

// 카테고리 등록 Test Case 2. - 카테고리 등록 (성공) - 대분류, 중분류 카테고리 추가
@Test
public void checkIdTest2() throws Exception{
  String no = categoryAddGetNo("상의", null, status().isOk());
  categoryAdd("티셔츠", Integer.parseInt(no), status().isOk());
}

// 카테고리 등록 Test Case 3. - 카테고리 등록 (성공) - 대분류, 중분류, 소분류 카테고리 추가
@Test
public void checkIdTest3() throws Exception{
  String no1 = categoryAddGetNo("상의", null, status().isOk());
  String no2 = categoryAddGetNo("티셔츠", Integer.parseInt(no1), status().isOk());
  categoryAdd("반팔 티셔츠", Integer.parseInt(no2), status().isOk());
}

// 카테고리 등록 Test Case 4. - 카테고리 이름 미입력
@Test
public void checkIdTest4() throws Exception{
  categoryAdd(null, null, status().isBadRequest());
}

// 카테고리 등록 Test Case 5. - 카테고리 이름 빈칸만 입력
@Test
public void checkIdTest5() throws Exception{
  categoryAdd(" ", null, status().isBadRequest());
}


/*
 * 테스트케이스에 사용될 함수들..
 */
// 카테고리 등록
public void categoryAdd(String name, Integer no, ResultMatcher rm) throws Exception {
  CategoryVO categoryVO = new CategoryVO();
  categoryVO.setCategory_name(name);
  categoryVO.setCategory_high_no(no);

  ResultActions resultActions = mockMvc
      .perform(post("/api/category/add")
      .contentType(MediaType.APPLICATION_JSON)
      .content(new Gson().toJson(categoryVO)));

  resultActions
    .andDo(print())
    .andExpect(rm);
}
// 카테고리 등록 no 파싱하기
public String categoryAddGetNo(String name, Integer no, ResultMatcher rm) throws Exception {
  CategoryVO categoryVO = new CategoryVO();
  categoryVO.setCategory_name(name);
  categoryVO.setCategory_high_no(no);

  ResultActions resultActions = mockMvc
      .perform(post("/api/category/add")
      .contentType(MediaType.APPLICATION_JSON)
      .content(new Gson().toJson(categoryVO)));

  resultActions
    .andDo(print())
    .andExpect(rm);

  return parsingNo(resultActions.andReturn().getResponse().getContentAsString());
}
```


### 2. 카테고리 리스트

**Request**

- GET api/category/list

**Response**

- 200: 성공
  - case1: 카테고리 리스트 조회 (성공)

```json
{
  "result" : "success",
  "message" : null,
  "data" : [ {
    "category_no" : 25,
    "category_name" : "상의",
    "category_high_no" : null
  }, {
    "category_no" : 26,
    "category_name" : "티셔츠",
    "category_high_no" : 25
  }, {
    "category_no" : 27,
    "category_name" : "반팔 티셔츠",
    "category_high_no" : 26
  }, {
    "category_no" : 28,
    "category_name" : "하의",
    "category_high_no" : null
  }, {
    "category_no" : 29,
    "category_name" : "청바지",
    "category_high_no" : 28
  } ]
}
```


**실제동작코드**

[CategoryController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/CategoryController.java)

```java
// 카테고리 조회
@GetMapping("list")
public ResponseEntity<JSONResult> categoryList() {

  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(categoryService.getList()));
}
```

**TC Code**

[CategoryControllerTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/CategoryControllerTest.java)

```java
// 카테고리 리스트 Test Case 1. - 카테고리 리스트 조회 (성공)
@Test
public void categoryListTest1() throws Exception{
  String no1 = categoryAddGetNo("상의", null, status().isOk());
  String no2 = categoryAddGetNo("티셔츠", Integer.parseInt(no1), status().isOk());
  categoryAdd("반팔 티셔츠", Integer.parseInt(no2), status().isOk());

  String no3 = categoryAddGetNo("하의", null, status().isOk());
  categoryAdd("청바지", Integer.parseInt(no3), status().isOk());

  categoryList(status().isOk());
}

// 카테고리 리스트
public void categoryList(ResultMatcher rm) throws Exception {
  mockMvc
  .perform(get("/api/category/list"))
  .andDo(print())
  .andExpect(status().isOk());
}
```


### 3. 카테고리 수정

**Request**

- POST api/category/update

|파라미터|이름|제한사항|필수|타입|
|---|---|---|---|---|
|category_no|카테고리 번호||O|Integer|
|category_name|카테고리 이름||O|String|
|category_high_no|상위 카테고리번호|미입력시 대분류로 들어감|X|Integer|

**Response**

- 200: 성공
  - case1: 카테고리 수정 (성공)
- 400: 실패
  - case2: 잘못된 카테고리 번호
  - case3: 해당 상위 카테고리 번호 없음

**실제동작코드**

[CategoryController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/CategoryController.java)

```java
// 카테고리 수정
@PostMapping("update")
public ResponseEntity<JSONResult> categoryUpdate(
    @RequestBody @Valid CategoryVO vo, BindingResult result
    ){

  // 상위 카테고리 존재 검사
  if (categoryService.checkCategoryNo(vo.getCategory_high_no())) {
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("상위 카테고리 없음"));
  }

  // 유효성 검사 실패시
  if(result.hasErrors()) {
    List<FieldError> list = result.getFieldErrors();
    String errorMsg = "";
    for(FieldError error : list) {
      errorMsg += error.getField() + "/";
    }
    errorMsg += "미입력";
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(errorMsg));
  }


  return categoryService.update(vo) ?
      ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("카테고리 수정 성공")) :
        ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("해당 카테고리 없음"));
}
```


[CategoryService.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/service/CategoryService.java)

```java
@Autowired
private CategoryDAO categoryDAO;

public Boolean update(CategoryVO vo) {
  return categoryDAO.update(vo);
}

public Boolean checkCategoryNo(Integer category_high_no) {
  // 상위 카테고리 번호가 null이면 해당 로직을 건너뛴다.
  if(category_high_no == null) {
    return false;
  }

  return categoryDAO.checkCategoryNo(category_high_no);
}
```


**TC Code**

[CategoryControllerTest.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/controller/api/CategoryControllerTest.java)

```java

// 카테고리 수정 Test Case 1. - 카테고리 수정 (성공)
@Test
public void categoryUpdateTest1() throws Exception{
  String[] no = categoryAddGetNo2("상의", null, status().isOk());

  CategoryVO categoryVO = new CategoryVO();
  categoryVO.setCategory_no(Integer.parseInt(no[0]));
  categoryVO.setCategory_name("shirt");
  categoryVO.setCategory_high_no("null".equals(no[1])? null : Integer.parseInt(no[1]));

  categoryUpdate(categoryVO, status().isOk());
}

// 카테고리 수정 Test Case 2. - 잘못된 카테고리 번호
@Test
public void categoryUpdateTest2() throws Exception{
  CategoryVO categoryVO = new CategoryVO();
  categoryVO.setCategory_no(-1);
  categoryVO.setCategory_name("shirt");
  categoryVO.setCategory_high_no(null);

  categoryUpdate(categoryVO, status().isBadRequest());
}

// 카테고리 수정 Test Case 3. - 해당 상위 카테고리 번호 없음
@Test
public void categoryUpdateTest3() throws Exception{
  String[] no = categoryAddGetNo2("상의", null, status().isOk());

  CategoryVO categoryVO = new CategoryVO();
  categoryVO.setCategory_no(Integer.parseInt(no[0]));
  categoryVO.setCategory_name("shirt");
  categoryVO.setCategory_high_no(-1);

  categoryUpdate(categoryVO, status().isBadRequest());
}

// 카테고리 수정
public void categoryUpdate(CategoryVO categoryVO, ResultMatcher rm) throws Exception {

  ResultActions resultActions = mockMvc
      .perform(post("/api/category/update")
      .contentType(MediaType.APPLICATION_JSON)
      .content(new Gson().toJson(categoryVO)));

  resultActions
    .andDo(print())
  .andExpect(rm);
}
// 카테고리 등록 no 파싱하기 + 상위 카테고리 no
public String[] categoryAddGetNo2(String name, Integer no, ResultMatcher rm) throws Exception {
  CategoryVO categoryVO = new CategoryVO();
  categoryVO.setCategory_name(name);
  categoryVO.setCategory_high_no(no);

  ResultActions resultActions = mockMvc
      .perform(post("/api/category/add")
      .contentType(MediaType.APPLICATION_JSON)
      .content(new Gson().toJson(categoryVO)));

  resultActions
    .andDo(print())
    .andExpect(rm);

  return parsingNo2(resultActions.andReturn().getResponse().getContentAsString());
}
```


### 4. 카테고리 삭제

**Request**

- POST api/category/delete

|파라미터|이름|제한사항|필수|타입|
|---|---|---|---|---|
|category_no|카테고리 번호||O|Integer|

**Response**

- 200: 성공
  - case1: 카테고리 삭제 (성공)


**실제동작코드**

[CategoryController.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/controller/api/CategoryController.java)

```java
// 카테고리 삭제
@PostMapping("delete")
public ResponseEntity<JSONResult> categoryDelete(
    @RequestBody Integer no, BindingResult result
    ){
  categoryService.delete(no);

  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("카테고리 삭제 성공"));
}
```


[CategoryService.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/service/CategoryService.java)

```java
@Transactional
public Boolean delete(Integer no) {
  return categoryDAO.delete(no);
}
```

[CategoryDAO.java](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/main/java/com/cafe24/shoppingmall/repository/CategoryDAO.java)

```java
public Boolean delete(Integer category_no) {
  sqlSession.delete("category.deleteCategoryProduct", category_no);
  return 1 == sqlSession.delete("category.delete", category_no);
}
```
