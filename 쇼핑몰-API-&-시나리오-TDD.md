
# 쇼핑몰 API & 시나리오 TDD

### 0. 공통사항

**Response**

|파라미터|설명|비고|
|-------|----|---|
|result|성공여부|success or fail|
|message|메시지|실패시 원인 메시지 송신|
|data|데이터|성공시 요청 데이터 송신|

**예시**

![예시](https://user-images.githubusercontent.com/41985778/61129137-b48fb780-a4ee-11e9-96c4-0a94cf27fc8d.png)

## 1. 회원가입

![회원가입](https://user-images.githubusercontent.com/41985778/61129138-b48fb780-a4ee-11e9-85fb-314af0b342cc.png)

#### API 목록

- ```GET /api/user/join``` (회원가입 페이지 요청)
- ```GET /api/user/checkId``` (아이디 중복 체크 요청)

  **Request**

  |파라미터|설명|제한사항|필수|타입|
  |-------|----|---|---|---|
  |id|아이디|길이제한 4 ~ 18, 한글,특수문자 입력 불가|O|String|

![checkId](https://user-images.githubusercontent.com/41985778/61129121-b0fc3080-a4ee-11e9-8f7d-4c86629622f1.png)

- ```POST /api/user/registerMember``` (회원등록 신청)

  **Request**

  |파라미터    |설명| 제한사항    |필수|타입|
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

![registerMember](https://user-images.githubusercontent.com/41985778/61129132-b3f72100-a4ee-11e9-87a5-68e24bee601b.png)

#### 참고

- 입력정보 검사 단계 시 중복 아이디 체크
  - 공격자가 악의로 중복된 아이디를 보낼 수 있기 때문에 입력정보 전에 아이디 중복 체크를 한번 더 한다.
- 입력정보 유효성 검사
  - 입력정보가 유효하지 않을 경우, 어떤 부분이 유효하지 않은 지 정보를 보내준다.

![validerror](https://user-images.githubusercontent.com/41985778/61129133-b3f72100-a4ee-11e9-99fc-ad571572e673.png)

- 암호화
  - SHA-512: 비밀번호
  - AES: 주소, 이메일, 일반전화, 휴대전화
- 약관동의
  - 본 시나리오에서는 생략, 이후 확장 구현

#### Test [코드](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/sinario/UserJoinSinarioTest.java)

- 시나리오: 회원가입 페이지 요청 -> 아이디 중복체크 요청 -> 회원등록 요청
  - 테스트케이스 1: 중복된 아이디 존재(실패)
  - 테스트케이스 2: 아이디 길이 3자리(실패)
  - 테스트케이스 3: 비밀번호 형식 특수문자 미포함(실패)
  - 테스트케이스 4: 잘못된 이메일 형식(실패)
  - 테스트케이스 5: 올바른 입력 양식 제출(성공)

## 2. 관리자 상품등록(기본)

![관리자상품등록(기본)](https://user-images.githubusercontent.com/41985778/61129134-b3f72100-a4ee-11e9-94ab-f74069c3a8c2.png)

#### API 목록

- ```POST /api/admin/login``` (관리자 로그인 요청)

  **Request**

  |파라미터|설명|필수|타입|
  |-------|----|---|---|---|
  |id|아이디|O|String|
  |pw|비밀번호|O|String|

![adminlogin](https://user-images.githubusercontent.com/41985778/61129113-ad68a980-a4ee-11e9-8017-3c37ef64cc3f.png)

- ```GET /api/admin/productAdmin``` (상품 관리 페이지 요청)
- ```POST /api/admin/productRegister``` (상품 등록 요청)

**Request**

|파라미터|설명|제한사항|필수|타입|
|---|---|---|---|---|
|name|상품명|최소 2글자 이상|O|String|
|description|상품설명||X|String|
|price|가격||O|Integer|
|salePrice|할인가격||X|Integer|
|categoryNo|카테고리번호||X|Integer|
|optionCode|옵션코드|ex) black/M/슬림핏|X|String|
|addPrice  |추가가격||X|Integer|
|stockNum|재고개수||X|Integer|
|stockAvail|판매가능수량||X|Integer|
|stockUse|재고사용여부|0 또는 1|X|String|
|display|진열상태|0 또는 1|X|String|
|productImgList|이미지 리스트|다음 표 참고|X|String|

**Request-productImgList**

|파라미터|설명|제한사항|필수|타입|
|---|---|---|---|---|
|filename|파일명||X|String|
|extension|확장자||X|String|
|imgType|이미지종류||X|String|

**예시**

```json
{
  "addPrice": 0,
  "description": "string",
  "display": "string",
  "name": "string",
  "optionCode": "string",
  "price": 0,
  "productImgList": [
    {
      "extension": "string",
      "filename": "string",
      "imgType": "string"
    }
  ],
  "salePrice": 0,
  "stockNum": 0,
  "stockUse": "string"
}
```


#### 참고

- 옵션
  - 본 시나리오에서 생략, 이후 확장 구현
- 카테고리
  - 본 시나리오에서 생략, 이후 확장 구현

#### Test [코드](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/sinario/AdminProductSinario.java)

- 시나리오: 관리자 로그인 요청 -> 상품관리 페이지 요청 -> 상품등록 요청
  - 테스트케이스 1: 이름 2글자 미만(실패)
  - 테스트케이스 2: 상품 등록(성공)
  - 테스트케이스 3: 상품 + 상품이미지 등록(성공)
  - 테스트케이스 4: 상품 + 상품이미지 + 상품재고 등록(성공)

## 3. 회원 주문 시나리오(장바구니)

![회원결제시나리오(장바구니)](https://user-images.githubusercontent.com/41985778/61129141-b5284e00-a4ee-11e9-8ee2-e7236271b5f9.png)

#### API 목록

- ```POST /api/user/login``` (사용자 로그인 요청)

**Request**

![사용자로그인](https://user-images.githubusercontent.com/41985778/61129136-b48fb780-a4ee-11e9-8158-2d5c79553592.png)

- ```GET /api/product/list``` (상품 목록 요청)

**Response**

```json
{
  "result": "success",
  "message": null,
  "data": [
    {
      "no": 1,
      "code": "p0000001",
      "name": "빅뱅이론 후드티",
      "description": "덕후들을 위한 후드티!",
      "price": 15000,
      "salePrice": 12500,
      "del": "0",
      "categoryNo": null,
      "productDetailNo": 2,
      "optionCode": "화이트/S/슬림핏",
      "addPrice": 1000,
      "stockNum": 15,
      "stockAvail": 15,
      "stockUse": "1",
      "display": "1",
      "detailDel": "0",
      "productImgList": null
    },
    {
      "no": 1,
      "code": "p0000001",
      "name": "빅뱅이론 후드티",
      "description": "덕후들을 위한 후드티!",
      "price": 15000,
      "salePrice": 12500,
      "del": "0",
      "categoryNo": null,
      "productDetailNo": 2,
      "optionCode": "화이트/S/슬림핏",
      "addPrice": 1000,
      "stockNum": 15,
      "stockAvail": 15,
      "stockUse": "1",
      "display": "1",
      "detailDel": "0",
      "productImgList": null
    }
  ]
}
```

- ```POST /api/cart/insert``` (상품 장바구니 담기)

![cartInsert](https://user-images.githubusercontent.com/41985778/61129114-ae014000-a4ee-11e9-8452-fca252dd10a0.png)

- ```GET /api/cart``` (장바구니 페이지 요청)
- ```POST /api/cart/update``` (장바구니 수량 변경)

![cartUpdate](https://user-images.githubusercontent.com/41985778/61129118-af326d00-a4ee-11e9-8933-e88ec38f336d.png)

- ```GET /api/order``` (주문 요청)
- ```POST /api/order/pay``` (결제 요청)

**Request**

```json
{
  "deliverAddr": "string",
  "deliverCost": 0,
  "deliverMsg": "string",
  "memberNo": 0,
  "orderAddr": "string",
  "orderEmail": "string",
  "orderName": "string",
  "orderTelHome": "string",
  "orderTelPhone": "string",
  "ordersDetail": [
    {}
  ],
  "payMethod": "string",
  "payment": 0,
  "point": 0,
  "pw": "string",
  "receiverName": "string",
  "receiverTelHome": "string",
  "receiverTelPhone": "string"
}
```

- ```GET /api/order/paySuccess``` (결제 완료)

![paySuccess](https://user-images.githubusercontent.com/41985778/61129126-b22d5d80-a4ee-11e9-8237-9e9ed654a832.png)

#### 참고
- 재고
  - 바로구매 또는 장바구니에서 구매하기를 눌렀을 때, DB에서 해당 제품 판매가능 수량 확인 후 0일 경우 장바구니 페이지로 redirect 및 해당 상품 품절 표기/ 1 이상일 경우 판매가능수량 -1을 하고 주문/결제 페이지 이동
- 로그인 세션 처리
  - 본 시나리오에서 생략, 이후 Interceptor와 같이 구현

#### Test [코드](https://github.com/chu1070y/cafe24-shoppingmall/blob/master/src/test/java/com/cafe24/shoppingmall/sinario/MemberOrderCartSinario.java)

- 시나리오: 사용자 로그인 요청 -> 상품목록 요청 -> 상품 장바구니에 담기 -> 장바구니 페이지 요청 -> 장바구니 수량 변경 -> 주문 요청 -> 결제 요청 -> 결제 완료
  - 테스트케이스 1: 사용자 비밀번호 틀림(실패)
  - 테스트케이스 2: 주문 요청시 판매가능수량 0인 경우(실패) - 결과: 장바구니 페이지 redirect
  - 테스트케이스 3: 주문 성공(성공)
