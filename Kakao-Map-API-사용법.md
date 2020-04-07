## Kakao Map API

지도를 이용하여 서비스를 제작하고 싶을 때, 지도 Open API를 사용해야합니다. 그래서 1일 300,000회를 무료로 사용 가능한 Kakao map API를 선택했습니다.

### 비교(Google Map Api vs Kakao Map Api vs Naver Map Api)

* 구글 맵 Api
    * 전세계 지도를 지원함
    * 일반 지도만 부를 경우 과금이 없음
    * 경로 검색, 스트리트 뷰, 검색 기능을 사용하면 과금이 생김(특정위치에 마커를 찍는 등)
    * 즉 맵이 동적으로 로드 될 때 마다 0.007$가 과금이 됨
    * 1일 무료 제공 한도 25,000건 ~ 28,500건
    * 모바일은 무료

* 카카오 맵 Api
    * 동적 지도 로딩에서 1일 300,000회 지원
    * 친숙한 UI 제공
    * 쉬운 개발 가이드
    * 다양한 샘플
    * 이용 횟수를 초과할 경우 별도 요금 발생

* 네이버 맵 Api
    * 동적 지도 로딩에서 월 600만의 무료 쿼터 제공
    * 모바일 지도로딩은 무료
    * 지도 개편
    * 무료 쿼터를 초과해서 사용하는 경우 별도의 과금이 발생

### 사용방법

1. [Kakao developer](https://developers.kakao.com/)에 들어간다.
2. 하단에 앱 개발 시작하기 누른다.
3. 앱을 생성을 한다.
4. 설정 - 일반 - 플랫폼에 DNS를 추가한다.
5. 설정 - 일반 - 앱키에서 [JavaScript 키]를 복사해 지도 API의 앱키로 사용한다.
6. 앱을 실행한다.

### 주의사항

* 등록된 사이트 도메인에서만 지도 API를 사용할 수 있습니다. 따라서 반드시 등록해야 합니다.
* 키를 넣으실 때 `<script type="text/javascript" src="//dapi.kakao.com/v2/maps/sdk.js?appkey=발급받은 APP KEY"></script>` 이렇게 하시면 됩니다.
* 라이브러리를 불러오려면 다음과 같이 하시면 됩니다.
    * `<script type="text/javascript" src="//dapi.kakao.com/v2/maps/sdk.js?appkey=APIKEY&libraries=LIBRARY"></script>`
        * 예) `<script type="text/javascript" src="//dapi.kakao.com/v2/maps/sdk.js?appkey=APIKEY&libraries=services"></script>`
        * 예) `<script type="text/javascript" src="//dapi.kakao.com/v2/maps/sdk.js?appkey=APIKEY&libraries=services,clusterer,drawing"></script>`

### 더 살펴보기

* 더 자세한 부분을 알고 싶으면 [다음](http://apis.map.kakao.com/web/guide/)을 참고해 주세요.

