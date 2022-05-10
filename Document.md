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

# mapshot.radius.{number_str}
반경 설정 객체

## value
### One
- 용도: 1km 반경의 속성을 정의합니다.
- parameter
    - 없음
- return value
    - sideBlockCount: 11
    - zoom: 18
### Two
- 용도: 2km 반경의 속성 값을 가집니다.
- parameter
    - 없음
- return value
    - sideBlockCount: 17
    - zoom: 18
### Five
- 용도: 5km 반경의 속성 값을 가집니다.
- parameter
    - 없음
- return value
    - sideBlockCount: 11
    - zoom: 16
### Ten
- 용도: 10km 반경의 속성 값을 가집니다.
- parameter
    - 없음
- return value
    - sideBlockCount: 21
    - zoom: 16


# mapshot.profile.Naver
네이버 지도 객체

## method
### setMapType (string type)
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
### setLevel (mapshot.radius.{Number} radius)
- 용도
    - 지도의 반경을 설정합니다
- parameter
    - mapshot.radius.One: 1km 반경
    - mapshot.radius.Two: 2km 반경
    - mapshot.radius.Five: 5km 반경
    - mapshot.radius.Ten: 10km 반경
- return value
    - 없음

### setKey(string apiKey)
- 용도
    - 네이버 지도 api의 개발 키를 설정합니다.
- parameter
    - apiKey: 개발 키
- return value
    - 없음


