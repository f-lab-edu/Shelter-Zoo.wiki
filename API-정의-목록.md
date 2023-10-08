# 회원 관련 API
## 회원가입
**URL**
```
POST /sign/up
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
GET /email/check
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
GET /nickname/check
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
POST /sign/in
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
PATCH /resign
```
**Request Parameters**
```
{}
```
## 내 정보
**URL**
```
GET /my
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
{}
```
## 입양 예약
**URL**
```
POST /adopt/{petSeq}
```
**Request Parameters**
{}
```
