### 공통 클래스
#### mapshot.coors. LatLng
```javascript
// 좌표 데이터 클래스 생성
// 1. 생성자로 위,경도 좌표 생성
var latlng = new mapshot.coors.LatLng(37.5642135, 127.0016985);

// 2. init으로 좌표 생성
// 위,경도 입력 순서 관계 X
latlng.init(127.0016985, 37.5642135) ;

// 좌표 가져오기
latlng.getX(); // 127.0016985
latlng.getY(); // 37.5642135
```
### Naver 전용 클래스
#### mapshot.radius.{Number}
```javascript
var radiusOne = mapshot.radius.One;
var radiusTwo = mapshot.radius.Two;
var radiusFive = mapshot.radius.Five;
var radiusTen = mapshot.radius.Ten;
```
#### mapshot.profile.Naver
```javascript
// 반경 1키로 설정
var radius = mapshot.radius.One;

var naverProfile = new mapshot.profile.Naver();
naverProfile.setLevel(radius);
naverProfile.setMapType("satellite_base");
naverProfile.setKey(dev-key);
```

#### mapshot.maps.NaverTile
```javascript
// 지도 관련 기능 클래스
var tile = new mapshot.maps.NaverTile();

// 2km 반경 타일의 사각형 남동쪽 좌표 가져오기
var radius = mapshot.radius.Two; 

var seLatLng = tile.getSE(radius, centerLatLng);
seLatLng.getX();
seLatLng.getY();

// 5km 반경 타일의 사각형 북서쪽 좌표 가져오기
radius = mapshot.radius.Five; 

// LatLng 클래스 리턴
var nwLatLng = tile.getNW(radius, centerLatLng);

// 이벤트 사용
document.body.addEventListener("naverTileOnLoadStart", function(e){
        document.getElementById("progressBar").max = e.detail.total;
    }
);

document.body.addEventListener("naverTileOnProgress", function(){
        document.getElementById("progressBar").value += 1;
    }
);

document.body.addEventListener("naverTileOnError", function(){
    alert("에러 발생");
});
```
- 10km 반경 캡쳐 사용 예시

```javascript
var latlng = new mapshot.coors.LatLng(37.5642135, 127.0016985);
var radius = mapshot.radius.Ten;

var naverProfile = new mapshot.profile.Naver();
naverProfile.setLevel(radius);
naverProfile.setMapType("satellite_base");
naverProfile.setKey(dev-key);

var tile = new mapshot.maps.NaverTile();
tile.draw(latlng, radius, naverProfile, function(canvas){
    canvas.toBlob(function (blob) {
        // do something...
    }, "image/jpeg");
});
```

### Kakao 전용 클래스
#### mapshot.profile.Kakao
```javascript
var latlng = new mapshot.coors.LatLng(37.5642135, 127.0016985);

var profile = new mapshot.profile.Kakao();

profile.setLevel(12);
profile.setMapType(kakao.maps.MapTypeId.SKYVIEW);
profile.setCenter(latlng);
profile.setProxyUrl("personalServerUrl");
```

#### mapshot.maps.KakaoTile
```javascript
var tile = new mapshot.maps.KakaoTile();
var profile = new mapshot.profile.Kakao();

// GET 방식 호출
tile.wakeUp("personalServerUrl", function(){
    tile.drawGet(profile, function(blob){
        // do something...
    });
});


// POST 방식 호출
var counter = 0;

function onWait(){
    counter++;

    if(counter >= 10){
        console.log("사용자가 많아 대기중입니다...");
    }
}

tile.wait("personalServerUrl", "serverAvailable!", 2000, onWait, function(){
    tile.drawPost(profile, function(blob){
        // do something...
    });
});

// 이벤트 사용
document.body.addEventListener("kakaoTileOnProgress", function(e){
    document.getElementById("progressBar").value = e.detail.percentage;
});

document.body.addEventListener("kakaoTileOnError", function(){
    alert("에러 발생");
});

```