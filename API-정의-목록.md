# 회원 관련 API
## 회원가입
**URL**
```
POST /user/sign/up
```
**Request Parameters**
```
{
  email : String,
  nickname : String,
  password : String
}
```
## 이메일 중복 검사
**URL**
```
GET /user/email/check/{email}
```
**Request Parameters**
```
{
  email : String
}
```
## 닉네임 중복 검사
**URL**
```
GET /user/nickname/check/{nickname}
```
**Request Parameters**
```
{
  nickname : String
}
```
## 로그인
**URL**
```
POST /user/sign/in
```
**Request Parameters**
```
{
  email : String,
  password : String
}
```
## 탈퇴
**URL**
```
PATCH /user/resign
```
**Request Parameters**
```
{}
```
## 내 정보
**URL**
```
GET /user/me
```
**Request Parameters**
```
{}
```
# 유기동물 관련 API
## 유기 동물 리스트
**URL**
```
GET /pet/list
```
**Request Parameters**
```
{
  gender : String,
  kind : String,
  neuter : String,
  careAddr : String,
  page : int,
  limit : int
}
```
## 동물 상세 페이지
**URL**
```
GET /pet/{petSeq}/detail
```
**Request Parameters**
```
{}
```
## 입양 예약
**URL**
```
POST /pet/adopt/{petSeq}
```
**Request Parameters**
```
{
  visitDate : String(yyyy-mm-dd HH:mm:ss),
}
```
## 입양 취소
**URL**
```
PATCH /pet/adopt/{petSeq}
```
**Request Parameters**
```
{}
```
## 입양 확정
**URL**
```
PATCH /pet/adopt/{petSeq}/success
```
**Request Parameters**
```
{}
```
## 관심 동물 추가
**URL**
```
POST /pet/pin/{petSeq}
```
**Request Parameters**
```
{}
```
## 관심 동물 해제
**URL**
```
DELETE /pet/pin/{petSeq}
```
**Request Parameters**
```
{}
```
## 관심 동물 리스트
**URL**
```
GET /pet/pin/list
```
**Request Parameters**
```
{
  page : int,
  limit : int
}
```
# 재화 관련 API
## 충전
**URL**
```
POST /money/charge/{amount}
```
**Request Parameters**
```
{
  chargeId : String(UUID)
}
```
## 재화로그 리스트
**URL**
```
GET /money/log/list
```
**Request Parameters**
```
{
  page : int,
  limit : int
}
```
## 재화로그 상세
**URL**
```
GET /money/log/detail/{logSeq}
```
**Request Parameters**
```
{}
```
# 후원 관련 API
## 후원 필요 동물 리스트
**URL**
```
GET /support/list
```
**Request Parameters**
```
{
  page : int,
  limit : int
}
```
## 후원하기
**URL**
```
POST /support/{supportSeq}
```
**Request Parameters**
```
{
  money : int
}
```
