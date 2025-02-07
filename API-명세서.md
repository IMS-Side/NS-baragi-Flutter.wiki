# API 명세서

(임시) 아직 작성 중.. 입니다...

Endpoint 항목이 작성된 API는 테스트까지 완료된 상태입니다.

! 퍼센트 변환 로직이 백에서 프론트로 넘어감에 따라 퍼센트로 변환하지 않고 단순 개수만 변환하도록 수정하였습니다.

## 주소

### 1. 행정동코드 가져오기 by 시군구명

* 요약: 시군구(안산시, 종로구 등)를 입력하면 매칭되는 행정동 코드를 가져옵니다. ex) 111000000

* Endpoint: `/address/hcode/{sigungu}`

* Method: `GET`

* Request: 
    * `None` // Replaced to URL Param 

* Response: 
    * `code`: Long

* Success Example:
    * `/address/getcode/시흥시`:

     ![image](https://github.com/user-attachments/assets/8b5eab83-9de1-448d-afac-bacd340a40ea)

## 날씨 동의/비동의

### 2. 현재 날씨 동의 비율 정보 가져오기 by 행정동코드

* 요약: 행정동코드를 입력하면 해당 구역의 공감비율을 퍼센트로 변환해서 가져옵니다.

* Endpoint: `/likes/ratio/{code}`

* Method: `GET`

* Request: 

    * `None` // Replaced to URL Param 

* Response: 
    * `percent`: int 

* Success Example:
    * `likes/ratio/4139000000` // 현재 시흥시에서 동의 45개, 비동의 5개를 받은 경우(90%)

    
    ![image](https://github.com/user-attachments/assets/fa1c4954-edd7-4afc-bf5c-6725c268e45b)


### 3. 날씨 동의/비동의 입력

* 요약: 현재 날씨에 동의하는지를 서버로 전송합니다.

* Endpoint: `/likes/add?code=&likes=`

* Method: `GET`

* Request parameters: 
    * `code`: Long 
    * `like`: int  // 1이면 동의, 0이면 비동의, 나머지 값은 변화 없음`

* Response: `None`

## 체감 날씨

### 4. 날씨 설문조사

* 요약: 현재 체감하는 날씨 정보를 서버로 전송합니다.

    * 요청 인자의 `value` 값은 5자리 숫자로, , 각 자리의 숫자는 차례대로(비, 습도, 햇살, 바람, 하늘상태)를 의미합니다. 예를 들어, `12134` 의 경우: `{비:안옴, 습도:보통, 햇살:안뜨, 바람:많이 붐, 하늘상태:흐림}` 와 같습니다.
    * 참고 이미지: 
     <img src="https://github.com/user-attachments/assets/9217dbb2-c35e-42af-811d-48fcf55a8933" width="360" height="auto" />

* Endpoint: `/weather/append?code=&value=`

* Method: `GET`

* Request parameters: 
    * `code`: Long 
    * `value`: int // 5자리 숫자

* Response: `None`


### 5. 체감날씨 비율 조회_1

* 요약: 현재 사람들이 체감하는 날씨를 퍼센트로 변환해서 가져옵니다.(하늘상태 제외)

* Method: `GET`

* Request: 
    * `code`: Long 

* Response: 
    * `name`: String
    * `hot_count`: int
    * `normal_count`: int
    * `cold_count`: int


### 6. 날씨 비율 조회_2

* 요약: 체감 하늘상태를 가져옵니다.

* Method: `GET`

* Request: 
    * `code`: Long 

* Response: 
    * `sunny_count`: int
    * `psunny_count`: int
    * `pcloudy_count`: int
    * `cloudy_count`: int

## 체감 옷

### 7. 옷 설문조사

* 요약: 사용자가 입은 옷 정보들을 서버로 전송합니다.

* Method: `고민중`

* Request parameters:
    * `code`: Long
    * `name`: String
    * // 추가예정

* Response: `None`


### 8. 옷 비율 조회

* 요약: 카테고리(외투, 상의, 하의) 별로 투표율 top2 항목 + 비율을 제공합니다.

* Method: `GET`

* Request: 
    * `code`: Long 

* Response:
    * `name`: String
    * `category`: String
    * `cold_percent`: int
    * `normal_percent`: int
    * `hot_percent`: int


