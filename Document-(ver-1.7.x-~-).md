# mapshot.coors.LatLng
좌표 객체

## method
### constructor()
- 용도
    - 좌표 클래스를 정의합니다.
    - init을 사용해 재정렬됩니다
- parameter
    - lat: 위도 or 경도 값
    - lng: 위도 or 경도 값
- return value
    - 없음

### init()
- 용도 
    - 사용자의 위,경도 입력을 x,y 값으로 구분
    - 대한민국을 기준으로 작동합니다
    - 큰 값(경도)이 x 값으로 설정됩니다.
    - 작은 값(위도)이 y 값으로 설정됩니다. 
- parameter
    - lat: 위도 or 경도 값
    - lng: 위도 or 경도 값
- return value
    - 없음

### getX()
- 용도
    - x(경도) 값을 반환합니다
- parameter
    - 없음
- return value
    - type: number
    - value: x(경도) 값

### getY()
- 용도
    - y(위도) 값을 반환합니다
- parameter
    - 없음
- return value
    - type: number
    - value: y(위도) 값

# mapshot.radius.One.{company_str}
1km 반경 설정 객체

## value
### Naver
- 용도: 네이버 지도의 1km 반경 속성을 정의합니다.
- parameter
    - 없음
- return value
    - { sideBlockCount: 11, zoom: 18 }

### Kakao
- 용도: 카카오 지도의 1km 반경 속성을 정의합니다.
- parameter
    - 없음
- return value
    - { level:1, width:5000 }

### Google
- 용도: 구글 지도의 1km 반경 속성을 정의합니다.
- parameter
    - 없음
- return value
    - { level:1, width:6000 }


# mapshot.radius.Two.{company_str}
2km 반경 설정 객체

## value
### Naver
- 용도: 네이버 지도의 2km 반경 속성을 정의합니다.
- parameter
    - 없음
- return value
    - { sideBlockCount: 17, zoom: 18 }

### Kakao
- 용도: 카카오 지도의 2km 반경 속성을 정의합니다.
- parameter
    - 없음
- return value
    - { level:2, width:4000 }

### Google
- 용도: 구글 지도의 2km 반경 속성을 정의합니다.
- parameter
    - 없음
- return value
    - { level:2, width:5000 }


# mapshot.radius.Five.{company_str}
5km 반경 설정 객체

## value
### Naver
- 용도: 네이버 지도의 5km 반경 속성을 정의합니다.
- parameter
    - 없음
- return value
    - { sideBlockCount: 11, zoom: 16 }

### Kakao
- 용도: 카카오 지도의 5km 반경 속성을 정의합니다.
- parameter
    - 없음
- return value
    - { level:5, width:5000 }

### Google
- 용도: 구글 지도의 5km 반경 속성을 정의합니다.
- parameter
    - 없음
- return value
    - { level:5, width:6000 }


# mapshot.radius.Ten.{company_str}
10km 반경 설정 객체

## value
### Naver
- 용도: 네이버 지도의 10km 반경 속성을 정의합니다.
- parameter
    - 없음
- return value
    - { sideBlockCount: 21, zoom: 16 }

### Kakao
- 용도: 카카오 지도의 10km 반경 속성을 정의합니다.
- parameter
    - 없음
- return value
    - { level:10, width:5000 }

### Google
- 용도: 구글 지도의 10km 반경 속성을 정의합니다.
- parameter
    - 없음
- return value
    - { level:10, width:6000 }


# mapshot.profile.Naver
네이버 지도 설정 프로파일

## method
### setMapType ()
- 용도
    - 네이버 지도의 종류를 결정합니다. 
- parameter
    - basic: 일반  
    - traffic: 교통 지도  
    - satellite: 위성 
    - satellite_base: 위성 배경  
    - terrain: 지형도  
    - [네이버 staticMap mapType참고](https://api.ncloud-docs.com/docs/ai-naver-mapsstaticmap-raster)
- return value
    - 없음
### setLevel ()
- 용도
    - 지도의 반경을 설정합니다
- parameter
    - mapshot.radius.One: 1km 반경
    - mapshot.radius.Two: 2km 반경
    - mapshot.radius.Five: 5km 반경
    - mapshot.radius.Ten: 10km 반경
- return value
    - 없음

### setKey()
- 용도
    - 네이버 지도 api의 개발 키를 설정합니다.
- parameter
    - apiKey: 개발 키
- return value
    - 없음

# mapshot.maps.NaverTile
네이버 지도 객체

## method
### getSE ()
- 용도
    - 설정된 반경의 남동쪽 좌표를 가져옵니다
- parameter
    - radius: 지도의 반경입니다.
    - latlng: 지도의 중심점 좌표입니다.
- return value
    - type: mapshot.coors.LatLng
    - value: 해당 반경의 남동쪽 좌표 클래스

### getSW ()
- 용도
    - 설정된 반경의 남서쪽 좌표를 가져옵니다
- parameter
    - radius: 지도의 반경입니다.
    - latlng: 지도의 중심점 좌표입니다.
- return value
    - type: mapshot.coors.LatLng
    - value: 해당 반경의 남서쪽 좌표 클래스

### getNE ()
- 용도
    - 설정된 반경의 북동쪽 좌표를 가져옵니다
- parameter
    - radius: 지도의 반경입니다.
    - latlng: 지도의 중심점 좌표입니다.
- return value
    - type: mapshot.coors.LatLng
    - value: 해당 반경의 북동쪽 좌표 클래스

### getNW ()
- 용도
    - 설정된 반경의 북서쪽 좌표를 가져옵니다
- parameter
    - radius: 지도의 반경입니다.
    - latlng: 지도의 중심점 좌표입니다.
- return value
    - type: mapshot.coors.LatLng
    - value: 해당 반경의 북서쪽 좌표 클래스

### draw ()
- 용도
    - 설정된 중심좌표, 반지름에 해당하는 범위의 위성사진을 canvas에 그립니다.
    - canvas는 onSuccessCallback의 인자로 전달됩니다.
- parameter
    - latlng: 중심점의 좌표입니다.
    - radius: 중심점으로부터 캡쳐해올 반경입니다.
    - naverProfile: 네이버 staticMap Api 정보가 담긴 클래스입니다.
    - onSuccessCallback: draw 함수가 끝나면 실행될 콜백함수입니다.
- return value
    - type: 콜백함수를 통한 canvas 전달
    - value: canvas

## event
### naverTileOnLoadStart ()
- 용도
    - canvas에 이미지를 받아오기 전, 총 몇장의 사진을 수집할 예정인지 알려줍니다
- parameter
    - 없음
- return value
    - type: detail.total (number)
    - value: 총 수집할 사진 갯수

### naverTileOnProgress ()
- 용도
    - 사진이 수집될때 마다 발생하는 이벤트입니다.
- parameter
    - 없음
- return value
    - 없음

### naverTileOnError ()
- 용도
    - 사진 수집에 실패할 때 마다 발생하는 이벤트입니다.
- parameter
    - 없음
- return value
    - 없음

# mapshot.profile.Proxy
프록시 서버 지도 설정 프로파일

## method
### setLevel ()
- 용도
    - 지도의 반경을 설정합니다
- parameter
    - 서버 세팅에 따름
- return value
    - 없음

### setMapType ()
- 용도
    - 지도의 종류를 선택합니다
- parameter
    - 서버 세팅에 따름
- return value
    - 없음

### setCenter ()
- 용도
    - 지도의 중심점을 설정합니다
- parameter
    - mapshot.radius.One: 1km 반경
    - mapshot.radius.Two: 2km 반경
    - mapshot.radius.Five: 5km 반경
    - mapshot.radius.Ten: 10km 반경
- return value
    - 없음

### setProxyUrl ()
- 용도
    - 프록시 서버의 url를 설정합니다
- parameter
    - 서버 세팅에 따름
- return value
    - 없음

### setCompanyType ()
- 용도
    - 지도를 가져올 회사를 설정합니다
- parameter
    - 서버 세팅에 따름
- return value
    - 없음


# mapshot.profile.ProxyTile
프록시 서버 지도 생성 타일

## method
### requestImage ()
- 용도
    - 지도 이미지를 요청합니다
- parameter
    - proxyProfile: mapshot.proxy.ProxyProfile
    - uuid: string 자료형
    - onSuccess: 성공 시 수행할 콜백 함수
- return value
    - 없음


## event
### proxyTileOnProgress ()
- 용도
    - 이미지 전송이 진행 중일 때 발생합니다
- parameter
    - 없음
- return value
    - type: detail.percentage(number)
    - value: 진행 상황, 백분율

### proxyTileOnError()
- 용도
    - 이미지 전송 중 에러 발생 시 발생합니다
- parameter
    - 없음
- return value
    - 없음
