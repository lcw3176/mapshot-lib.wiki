## coors
좌표 객체

## method
### constructor (number lat, number lng)
- 용도
    - 좌표 클래스를 정의합니다.
- parameter
    - lat: 위도 or 경도 값
    - lng: 위도 or 경도 값
    - init을 사용해 재정렬됩니다
- return value
    - 없음

### init (number lat, number lng)
- 용도 
    - 사용자의 위,경도 입력을 x,y 값으로 구분
- parameter
    - lat: 위도 or 경도 값
    - lng: 위도 or 경도 값
    - 대한민국을 기준으로 작동합니다
    - 큰 값(경도)이 x 값으로 설정됩니다.
    - 작은 값(위도)이 y 값으로 설정됩니다. 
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
