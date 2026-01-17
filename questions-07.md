# 문제은행 7강 - 제네릭 타입
## 문제 1. 배열의 첫 번째 요소를 반환하는 함수를 작성하세요. 배열의 요소 타입에 관계없이 작동해야 합니다.
1. 함수 이름: getFirstElement
2. 입력: 제네릭 배열
3. 출력: 배열의 첫 번째 요소
```javascript
// 매개변수, 리턴타입 정의 필요 
function getFirstElement(array) {
  // 여기에 구현
}

// 테스트 코드
console.log(getFirstElement([1, 2, 3])); // 1
console.log(getFirstElement(["a", "b", "c"])); // "a"
console.log(getFirstElement([])); // undefined
```

## 문제 2. 숫자 배열인지 문자열 배열인지 확인하는 함수를 작성하세요.
1. 함수 이름: isNumberArray
2. 입력: 제네릭 배열
3. 출력:
   - 배열이 숫자 배열이면 true.
   - 그렇지 않으면 false.
```javascript
// 매개변수, 리턴타입 정의 필요 
function isNumberArray(array) {
  // 여기에 구현
}

// 테스트 코드
console.log(isNumberArray([1, 2, 3])); // true
console.log(isNumberArray(["a", "b", "c"])); // false
console.log(isNumberArray([])); // true (빈 배열은 숫자 배열로 간주)
```

## 문제3. 다음 조건을 만족하는 조건부 타입을 작성하시오
1. 조건부 타입 정의
   - 타입 이름: IsArray<T>
   - 입력 타입 T가 배열 타입이면 true를 반환합니다.
   - 그렇지 않으면 false를 반환합니다.
```javascript
// 조건부 타입 정의
type IsArray<T> = /* 여기에 작성 */;

```

## 문제4. 객체의 모든 속성에 대해 기본값을 추가하는 타입을 작성하세요.
1. 유틸리티 타입 정의:
   - 타입 이름: WithDefault<T>
   - 입력: 객체 타입 T
   - 출력: 모든 속성 값의 타입이 [originalType, defaultType]의 튜플로 변경된 타입.

2. 테스트:
   - WithDefault<T>를 활용하여 객체 타입을 변환하고, 변환된 타입의 객체를 작성하세요.
```javascript
// Mapped Type 정의
type WithDefault<T> = {
  // 여기에 작성
};

// 테스트 코드
type Original = { id: number; name: string; isActive: boolean };
type WithDefaults = WithDefault<Original>;

// 기대 결과:
// type WithDefaults = {
//   id: [number, number];
//   name: [string, string];
//   isActive: [boolean, boolean];
// }
```
    
## 문제 5. 사용자 정보를 나타내는 객체 배열에서 특정 속성만 추출하는 함수를 작성하세요.
1. 함수 이름: pluck
2. 입력:
   - 객체 배열: 제네릭 타입 배열
   - 속성 이름: 제네릭 타입
   - 출력: 속성 값 배열
```javascript
// 매개변수, 리턴 타입 정의 필요 
function pluck(array, key):  {
  // 여기에 구현
}

// 테스트 코드
const users = [
  { id: 1, name: "Alice" },
  { id: 2, name: "Bob" },
];

console.log(pluck(users, "id")); // [1, 2]
console.log(pluck(users, "name")); // ["Alice", "Bob"]
```