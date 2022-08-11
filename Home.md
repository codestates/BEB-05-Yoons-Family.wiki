## Welcome to the BEB-05-Yoons-Family wiki!

## <API 명세서>

### - NFT 보유 목록 조회

#### **Request**

GET /explore

Parameter
|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|account|문자열|해당 계정이 소유하고 있는 NFT 조회|필수 아님|
|name|문자열|해당 이름에 대응하는 NFT 조회|필수 아님|

ex)
/explore?account=0x...
/explore?name=...

parameter가 없는 GET 요청은 서버에 등록되어 있는 모든 NFT를 조회합니다.

#### **Response**

응답은 다음과 같은 JSON 형식입니다.

[
    {
        "token_id": 1,
        "token_img": "이미지 주소",
        "token_name": "토큰 이름",
        "token_owner": "owner 계정",
        "token_description": "description",
        "token_price": 2.3
    },
    ...
]

메세지에서 사용하는 속성은 다음과 같습니다.
|parameter|Type|Description|
|---------|----|-----------|
|token_id|숫자|발급된 NFT의 고유한 tokenId|
|token_img|문자열|NFT의 이미지 링크|
|token_name|문자열|NFT의 이름|
|token_owner|문자열|NFT를 소유하고 있는 주소|
|token_description|문자열|NFT에 대한 설명|
|token_price|숫자|NFT의 가격|

---

### - 지갑 연결 시 계정 정보 저장

#### **Request**

POST /connect

요청 형식 : JSON

Parameter
|Parameter|Type|Description|Necessary|
|---------|----|-----------|---------|
|user_account|문자열|해당 유저의 계정|필수|
|user_nickname|문자열|해당 유저의 닉네임|필수 아님|
|user_balance|문자열|해당 유저의 잔고|필수|