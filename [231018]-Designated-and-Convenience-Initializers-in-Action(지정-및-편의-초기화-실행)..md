# Designated and Convenience Initializers in Action(지정 및 편의 초기화 실행).

다음 예제에서는 designated initializers(지정된 초기화), convenience initializers(편의 초기화) 및 automatic initializer(자동 초기화) 상속(inheritance)이 실행되는 모습을 보여줍니다.

이 예제에서는 Food, RecipeIngredient 및 ShoppingListItem이라는 세 가지 클래스의 계층 구조를 정의하고 해당 초기화 프로그램이 상호 작용하는 방식을 보여줍니다.

---

## 1️⃣ Food 클래스 계층 구조.

계층 구조의 기본 클래스는 Food라고 하며, 이는 식품의 이름을 캡슐화하는 간단한 클래스입니다.
Food 클래스는 name이라는 단일 String 속성(Property)을 도입하고 Food 인스턴스를 생성하기 위한 두 개의 초기화 프로그램(initializers)을 제공합니다.

```swift
class Food {
    var name: String
    init(name: String) {
        self.name = name
    }
    convenience init() {
        self.init(name: "[Unnamed]")
    }
}
```

- 아래 그림은 Food 클래스의 초기화 체인을 보여줍니다.

<img src = "https://github.com/devKobe24/images/blob/main/FoodClassChain.png?raw=true"></br>

클래스에는 기본 멤버와이즈 초기화(default memberwise initializer)가 없으므로 Food 클래스는 name이라는 단일 인수(single argument)를 취하는 지정된 초기화(designated initializer)를 제공합니다.
이 초기화 프로그램(initializer)은 특정 name을 가진 새로운 Food 인스턴스를 생성하는데 사용될 수 있습니다.

```swift
let nameMeat = Food(name: "Bacon")
// nameMeat's name is "Bacon"
```

Food 클래스의 `init(name: String)` 이니셜라이저는 지정된 이니셜라이저(designated initializer)로 제공됩니다.
왜냐하면 새 Food 인스턴스의 모든 저장된 속성(stored property)이 완전히 초기화되도록 보장하기 때문입니다.
Food 클래스에는 슈퍼클래스가 없으므로 `init(name: String)` 초기화 프로그램(initializer)은 초기화를 완료하기 위해 `super.init()`를 호출할 필요가 없습니다.

Food 클래스는 또한 인수(arguments)가 없는 `convenience initializer(편의 초기화)`, `init()`를 제공합니다.
`init()` 초기화 프로그램(initializer)은 이름 값이 `[Unnamed]`인 Food 클래스의 `init(name: String)`에 위임(delegating)하여 새 음식에 대한 default placeholder name를 제공합니다.

```swift
let mysteryMeat = Food()
// mysteryMeat's name is "[Unnamed]"
```

---

## 2️⃣ RecipeIngredient 클래스 계층 구조.

계층 구조의 두 번째 클래스는 `RecipeIngredient`라는 `Food`의 하위 클래스입니다.
`RecipeIngredient` 클래스는 요리 레시피의 재료를 모델링합니다.
이는 `quantity`라는 `Int`속성(Food에서 상속받은 name 속성(property) 외에도)을 도입하고 `RecipeIngredient` 인스턴스를 생성하기 위한 두 개의 초기화 프로그램(`initializers`)을 정의합니다.

```swift
class RecipeIngredient: Food {
    var quantity: Int
    init(name: String, quantity: Int) {
        self.quantity = quantiry
        super.init(name: name)
    }
    override convenience init(name: String) {
        self.init(name: name, quantity: 1)
    }
}
```

- 아래 그림은 RecipeIngredient 클래스의 초기화 체인을 보여줍니다.

<img src = "https://github.com/devKobe24/images/blob/main/RecipeIngredientClassChain.png?raw=true"></br>

`RecipeIngredient` 클래스에는 새로운 `RecipeIngredient` 인스턴스의 모든 속성(`Property`)을 채우는데 사용할 수 있는 단일 지정 초기화 프로그램(`single designated initializer`)인 `init(name: String, amount: Int)`가 있습니다.
전달된 `quantity` 인수(`argument`)를 `RecipeIngredient`에 의해 도입된 유일한 새 속성(new property)인 `quantity` 속성(property)에 할당하는 것으로 시작됩니다.
그런 다음 이닐셜라이저는 Food 클래스의 `init(name: String)` 이니셜라이저까지 위임(`delegates`)합니다.
이 과정은 [Two-Phase Initialization](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/initialization/#Two-Phase-Initialization)의 `safety check 1`을 만족합니다.

`RecipeIngredient`는 `name` 만으로 `RecipeIngredient` 인스턴스를 생성하는 데 사용되는 `convenience initializer(편의 초기화)`인 `init(name: String)`도 정의합니다.
이 `convenience initializer`는 명시적인 quantity 없이 생성된 `RecipeIngredient` 인스턴스에 대해 quantity을 1로 가정합니다.
이 `convenience initializer` 정의를 통해 `RecipeIngredient` 인스턴스를 더 빠르고 편리하게 생성할 수 있으며 여러 `single-quantity(단일 수량)` `RecipeIngredient` 인스턴스를 생성할 때 코드 중복을 방지할 수 있습니다.
이 `convenience initializer`는 단순히 클래스의 지정된 초기화에 위임하여 `quantity` 값 1을 전달합니다.

`RecipeIngredient`에서 제공하는 `init(name: String)` `convenience initializer(편의 초기화)`는 `Food`의 `init(name: String)` `designated initializer(지정 초기화)`와 동일한 매개변수를 사용합니다.
이 `convenience initializer(편의 초기화)`는 상위 클래스(superclass)의 `designated initializer(지정된 초기화)`를 재정의하기 때문에 재정의 수정자(`override modifier`)로 표시되어야 합니다.([Initializer Inheritance and Overriding](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/initialization/#Initializer-Inheritance-and-Overriding)에 설명된 대로).

`RecipeIngredient`는 `convenience initializer(편의 초기화)`로 `init(name: String)` 초기화를 제공하지만 그럼에도 불구하고 `RecipeIngredient`는 상위클래스의 모든 `designated initializers(지정 초기화)`구현을 제공했습니다.
따라서 `RecipeIngredient`는 상위 클래스의 모든 `convenience initializers(편의 초기화)`도 자동으로 상속합니다.

이 예에서 `RecipeIngredient`의 슈퍼 클래스는 `Food`이며, 여기에는 `init()`라는 `단일 편의 초기화(a single convenience initializer)`가 있습니다.
따라서 이 초기화 프로그램은 `RecipeIngredient`에 의해 상속됩니다.
`init()`의 상속된 버전은 `Food` 버전이 아닌 `RecipeIngredient` 버전의 `init(name: String)`에 위임한다는 점을 제외하면 `Food` 버전과 정확히 동일한 방식으로 작동합니다.

- 이 세가지 이니셜라이저는 모두 새 `RecipeIngredient` 인스턴스를 생성하는 데 사용할 수 있습니다.

```swift
let oneMysteryItem = RecipeIngredient()
let oneBacon = RecipeIngredient(name: "Bacon")
let sixEggs = RecipeIngredient(name: "Eggs", quantity: 6)
```

---

## 3️⃣ ShoppingListItem 클래스 계층 구조.

계층 구조의 세 번째이자 마지막 클래스는 `ShoppingListItem`이라는 `RecipeIngredient`의 하위 클래스입니다.
`ShoppingListItem` 클래스는 `shopping list`에 표시되는 `recipe ingredient`를 모델링합니다.

`쇼핑 목록(shopping list)`의 `모든 항목(every item)`은 `"구매하지 않음(unpurchased)"`으로 시작됩니다.
이 사실을 표현하기 위해 `ShoppingListItem`은 기본값이 `false`인 `purchased(구매)`라는 `Bool` 속성을 도입합니다.
`ShoppingListItem`은 또한 `ShoppingListItem` 인스턴스의 텍스트 설명을 제공하는 `computed description property(계산된 설명 속성)`을 추가합니다.

```swift
class ShoppingListItem: RecipeIngredient {
    var purchased: Bool = false
    var description: String {
        var output = "\(quantity) x \(name)"
        output += purchased ? " ✔" : " ✘"
        return output
    }
}
```

> NOTE 📝
> `ShoppingListItem`은 구매에 대한 초기 값을 제공하기 위한 초기화를 정의하지 않습니다.
> 왜냐하면 쇼핑 목록의 항목(여기에 모델링된 대로)은 항상 구매되지 않은 상태에서 시작되기 때문입니다.

소개하는 모든 속성에 대한 기본값을 제공하고 초기화 프로그램 자체를 정의하지 않기 때문에 `ShoppingListItem`은 상위 클래스에서 모든 `designated and convenience initializer(지정 초기화 및 편의 초기화)`를 자동으로 상속합니다.

- 아래 그림은 세 클래스 모두에 대한 전체 초기화 체인을 보여줍니다.

<img src = "https://github.com/devKobe24/images/blob/main/initializersExample03~dark@2x.png?raw=true"></br>

상속된 이니셜라이저 세 개를 모두 사용하여 새 `ShoppingListItem` 인스턴스를 생성할 수 있습니다.

```swift
var breakfastList = [
    ShoppingListItem(),
    ShoppingListItem(name: "Bacon"),
    ShoppingListItem(name: "Eggs", quantity: 6),
]
breakfastList[0].name = "Orange juice"
breakfastList[0].purchased = true
for item in breakfastList {
    print(item.description)
}

// 1 x Orange juice ✔
// 1 x Bacon ✘
// 6 x Eggs ✘
```

여기서는 세 개의 새로운 `ShoppingListItem` 인스턴스를 포함하는 배열 리터럴에서 `breakfastList`라는 새 배열이 생성됩니다.
배열의 유형은 `[ShoppingListItem]`으로 유추됩니다.
배열이 생성된 후 배열 시작 부분의 `ShoppingListItem` 이름이 `"[Unnamed]"`에서 `"Orange juice"`로 변경되고 구매된 것으로 표시됩니다.
배열의 각 항목에 대한 설명을 `print` 하면 해당 항목의 기본 상태가 예상대로 설정되었음을 알 수 있습니다.

---

- [Apple Docs - Initialization](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/initialization/#Designated-and-Convenience-Initializers-in-Action)