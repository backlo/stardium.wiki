## Daum Post APi

웹 사이트에서 주소를 입력 받을 때 꼭 필요한 우편 번호 검색 기능을 제공해주는 Api입니다. Daum 우편번호 서비스를 이용해 쉽고 간편하게 우편번호를 검색해서 도로명 주소 입력 기능을 만들 수 있고 쉽게 주소를 찾을 수 있습니다.

### 특징

1. Key를 발급 받을 필요가 없습니다.
2. 사용량에 대한 제한은 전혀 없습니다.
3. 기업용이든 상업적 용도이든 상관없이 무조건 무료로 사용 가능합니다.
4. 도로명 주소, 지번 주소, 영문 주소까지 모두 확인 가능합니다.
5. 행정 안전부에서 제공하는 주소 DB를 직접 업데이트 받고 있으며 가장 최신 데이터를 사용할 수 있습니다.
6. 모든 브라우저를 지원합니다.

### 사용법

* 통합 로딩 방식 : postcode.v2.js 라는 이름의 파일 로딩을 통해 우편번호 서비스를 이용하실 수 있습니다.
```
<script src="https://t1.daumcdn.net/mapjsapi/bundle/postcode/prod/postcode.v2.js"></script>
<script>
    new daum.Postcode({
        oncomplete: function(data) {
            // 팝업에서 검색결과 항목을 클릭했을때 실행할 코드를 작성하는 부분입니다.
            // 예제를 참고하여 다양한 활용법을 확인해 보세요.
        }
    }).open();
</script>
```
* 동적 로딩 방식: Loader파일 로딩 후에, Core파일을 개발자가 원하는 부분에서 별도 로딩이 가능합니다.
```
<!--autoload=false 파라미터를 이용하여 자동으로 로딩되는 것을 막습니다.-->
<script src="http://dmaps.daum.net/map_js_init/postcode.v2.js?autoload=false"></script>
<!-- !!중요. - autoload=false 를 반드시 붙혀주셔야 합니다.-->
<script>
    //load함수를 이용하여 core스크립트의 로딩이 완료된 후, 우편번호 서비스를 실행합니다.
    daum.postcode.load(function(){
        new daum.Postcode({
            oncomplete: function(data) {
                // 팝업에서 검색결과 항목을 클릭했을때 실행할 코드를 작성하는 부분입니다.
                // 예제를 참고하여 다양한 활용법을 확인해 보세요.
            }
        }).open();
    });
</script>
```

### 참고
* 예제를 참고하시려면 [여기](http://postcode.map.daum.net/guide)를 클릭해주세요.