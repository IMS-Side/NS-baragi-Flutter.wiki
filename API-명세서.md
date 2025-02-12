# API 명세서

(임시) 아직 작성 중.. 입니다...

Endpoint 항목이 작성된 API는 테스트까지 완료된 상태입니다.

! 퍼센트 변환 로직이 백에서 프론트로 넘어감에 따라 퍼센트로 변환하지 않고 단순 개수만 변환하도록 수정하였습니다.

! 날씨, 옷 로직을 고유코드&답변번호로 수정 중입니다.. 날씨[미완] 옷[진행 중]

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

### 2. 현재 날씨 공감 정보 가져오기 by 행정동코드

* 요약: 행정동코드를 입력하면 해당 구역의 공감개수를 가져옵니다.

* Endpoint: `/likes/result/{code}`

* Method: `GET`

* Request: 

    * `None` // Replaced to URL Param 

* Response: 
    * `code`: Long
    * `likes`: int
    * `dislikes`: int

* Success Example:
    * `likes/result/4139000000` // 현재 시흥시에서 공감 52개, 비공감 7개를 받은 경우(90%)

    
    ![image](https://github.com/user-attachments/assets/63f8d9b9-e94c-48da-a026-0b8ca6ed70d9)


### 3. 날씨 공감/비공감 입력

* 요약: 현재 날씨에 공감하는지를 서버로 전송합니다.

* Endpoint: `/likes/add?code=&likes=`

* Method: `GET`

* Request parameters: 
    * `code`: Long 
    * `like`: int  // 1이면 공감, 0이면 비공감, 나머지 값은 변화 없음`

* Response: `None`

## 체감 날씨

### 4. 날씨 설문조사

* 요약: 현재 체감하는 날씨 정보를 서버로 전송합니다.

    * 각 날씨 항목에는 고유코드를 부여하였습니다. {비:0, 습도:1, 햇살:2, 바람:3, 하늘상태:4}
    * 또한 응답에 해당하는 부분은 왼쪽부터 0으로 시작하는 값으로 설정하였습니다.
     
    * 참고 이미지: 
     <img src="https://github.com/user-attachments/assets/9217dbb2-c35e-42af-811d-48fcf55a8933" width="360" height="auto" />

* Endpoint: `/weather/add`

* Method: `POST`

* RequestBody: 
    * `body`: 
        * `code`: Long 
        * `id`: int // 0(비), 1(습도), 2(햇살), 3(바람), 4(하늘상태)
        * `value`: int // 0, 1, 2, 3(하늘상태-흐림 전용)

* Response: `None`


### 5. 체감날씨 비율 조회_1

* 요약: 특정 지역의 사람들이 현재 체감하는 날씨정보를 가져옵니다.

    * value1은 설문조사 창의 가장 왼쪽을, value3은 가장 오른쪽을 의미합니다. 예를 들어 비의 경우, value1이 "없음"을, value3이 "많음"을 의미합니다.
    * 단, 하늘 상태의 경우 유일하게 value4를 활용하며, 이때 value4는 "흐림"을 의미합니다.
    * 모든 value(n) 변수는 투표 수를 의미합니다. 맨 아래 Success Example의 경우, 시흥시(413900000)에서는 34명이 "맑음"을, 18명이 "구름조금", ... 이런 식입니다.

* Endpoint: `weather/count/{code}`

* Method: `GET`

* Request: 
    * `code`: Long 

* Response:
    * `code`: Long 
    * `name`: String
    * `value1`: int
    * `value2`: int
    * `value3`: int
    * `value4`: int
    * `total`: int // 총합, 추가예정



* Success Example
    * `weather/count/4139000000` 입력 시:
    <img src="https://github.com/user-attachments/assets/8f2e594a-6768-4cd6-bd0d-b4a661bbcfce" height=500 width="auto"/>

## 체감 옷

### 6. 옷 설문조사

* 요약: 사용자가 입은 옷 정보들을 서버로 전송합니다.

* Method: `POST`

* Request parameters:
    * `value`:
        * `code`: Long
        * `id`: int // 옷 고유번호(figma 참조)
        * `value`: int // [0, 1, 2]

* Response: `None`


### 7. 옷 비율 조회

* 요약: 카테고리(외투, 상의, 하의) 별로 득표수가 가장 높은 상위 2개의 옷 정보를 제공합니다.

* Method: `GET`

* Request: 
    * `code`: Long 

* Response:
    * `name`: String
    * `category`: String
    * `cold_count`: int
    * `normal_count`: int
    * `hot_count`: int
    * `total`: int // 총합, 추가예정


