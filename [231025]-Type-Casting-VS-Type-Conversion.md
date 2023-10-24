# Type Casting 과 Type Conversion의 차이

Swift에서 Type Casting과 Type Conversion은 서로 다른 작업을 수행하며, 주로 다음과 같은 차이점을 보입니다.

---

## 1️⃣ 용도.

- **Type Casting**
    - Swift에서 type casting은 한 형태의 클래스 인스턴스를 다른 클래스 계층 내의 특정 클래스 형태로 간주하거나 확인하는데 사용됩니다.
        - 주로 **'as?', 'as!', 'is'** 와 같은 연산자를 사용하여 수행됩니다.
            - 이것은 주로 클래스와 서브클래스, 또는 프로토콜 구현 시에 적용됩니다.

- **Type Conversion**
    - 이것은 특정 값의 타입을 다른 타입의 값으로 바꾸는 것입니다.
        - 예를 들어, **'Int'** 를 **'Double'** 로 변환하거나 **'String'** 을 **'Int'** 로 변환하는 것과 같습니다.

## 2️⃣ 예시.

예시를 보면 다음과 같습니다.

- **Type Casting 예시**

```swift
class UITableViewCell {}
class CustomCell: UITableViewCell {}

let myCell: CustomCell = CustomCell()

func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
    guard let cell = tableView.dequeueReusableCell(withIdentifier: "myCell", for: indexPath) as? myCell else {
        return UITableVierCell
    }
    
    return cell
}
```

- **Type Conversion 예시**

```swift
let number: Int = 7
let doubleTypeNumber: Double = Double(number)
```

## 3️⃣ 안정성.

- **Type Casting**
    - **'as?'** 는 옵셔널 값을 반환하므로, 캐스팅이 실패할 경우 **'nil'** 을 반환합니다.
    - **'as!'** 는 강제 캐스팅이며, 실패 시 런타임 에러가 발생합니다.
        - 따라서 가능하면 **'as?'** 를 사용하여 안전하게 캐스팅을 시도하는 것이 좋습니다.

- **Type Conversion**
    - 타입 변환은 명시적으로 수행되어야 하며, 항상 성공적이라고 보장되지 않습니다.
        - 예를 들어, 문자열을 숫자로 변환할 때, 문자열이 숫자 형태가 아니면 변환이 실패합니다.

## 🙌 요약.

요약하자면, type casting은 주로 클래스와 서브클래스 간의 관계나 프로토콜 구현에서 사용되며, 값의 실제 타입을 변경하는 것이 아닌 해당 값이 특정 타입에 해당하는지 확인하거나 그 타입으로 간주하는데 사용됩니다.

반면에 type conversion은 실제 값의 타입을 다른 타입으로 변환하는데 사용됩니다.