# 열거형 연관값(Enumerations Associatied Values)

## Swift의 열거형

우선, Swift의 열거형(또는 "enum")은 관련된 값들을 함께 그룹화하는 방법입니다.
- 관련되지만 구별되는 값들을 모델링할 때 특히 유용합니다.
    - 예를 들면 다음과 같습니다.

```swift
enum Direction {
    case north
    case south
    case east
    case west
}
```

여기에서 **'Direction'** 이라는 **'enum'** 을 정의하고 네 가지 가능한 값이 있습니다.

## 연관 값의 필요성

이제 항목의 움직임을 추적하는 앱을 구축한다고 상상해봅시다.

항목이 북쪽으로 움직였다고 단순히 말하는 대신, 북쪽으로 얼마나 많은 단위로 움직였는지를 말하고 싶을 수 있습니다.

이 추가 정보는 단순한 열거형 케이스로는 표현할 수 없습니다.

- **이러한 경우에 연관 값이 효과를 발휘합니다.**
    - 연관 값은 enum 케이스에 추가 정보를 첨부할 수 있게 해줍니다.

## 연관 값이 있는 열거형 정의

- 움직임 예제를 사용하면 다음과 같습니다.

```swift
enum Movement {
    case north(Int)
    case south(Int)
    case east(Int)
    case west(Int)
}
```

- 여기에서 **'Movement'** enum의 각 케이스는 연관된 **'Int'** 값이 있습니다.
    - 이 정수는 해당 방향으로 항목이 움직인 단위를 나타낼 수 있습니다.

## 연관 값이 있는 열거형 사용하기

- 연관 값이 있는 열거형 케이스를 사용하려면 케이스와 함께 추가 정보를 제공합니다.

```swift
let move = Movement.north(5)
```

- 이는 북쪽으로 5단위로 움직였음을 나타냅니다.

## 연관 값 추출하기

enum 내부의 값에 작용하려면 switch 문과 패턴 매칭을 사용할 수 있습니다.

```swift
switch move {
    case .north(let units):
        print("북쪽으로 \(units)단위로 움직였습니다.")
    case .south(let units):
        print("남쪽으로 \(units)단위로 움직였습니다.")
    case .east(let units):
        print("동쪽으로 \(units)단위로 움직였습니다.")
    case .west(let units):
        print("서쪽으로 \(units)단위로 움직였습니다.")
}
```

- 위 코드에서 **'let'** 키워드는 열거형 케이스에서 연관 값을 추출할 수 있게 해주므로 코드에서 사용할 수 있습니다.

## 여러 연관 값

enum 케이스는 여러 연관 값도 가질 수 있으며, 그 값들은 다른 유형일 수도 있습니다.

움직임의 단위와 속도를 모두 캡쳐하려는 경우를 상상해봅시다.

```swift
enum Movement {
    case north(units: Int, speed: Double)
    // ... 다른 방향들도 동일하게
}
```

그런 다음 아래와 같이 사용할 수 있습니다.

```swift
let move = Movement.north(units: 5, speed: 2.5)
```

그리고 switch 문에서 값들을 비슷하게 추출할 수 있습니다.

```swift
switch move {
    case .north(let units, let speed):
        print("북쪽으로 \(units)단위로 \(speed)단위/초 속도로 움직였습니다.")
    // ... 다른 방향들도 동일하게
}
```

## 결론

Swift의 enum 연관 값은 각 enum 케이스에 추가적인, 문맥 특정 정보를 첨부할 수 있게 함으로써 훨씬 더 풍부한 데이터 모델링을 가능하게 합니다.

이는 간단한 값만으론 모든 상황의 뉘앙스를 캡처할 수 없을 때 특히 유용합니다.