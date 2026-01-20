# 문제은행 2강 - 객체 & 배열 & 튜플 타입

## 문제1. 아래 객체를 보고 user의 타입을 작성하세요
```javascript
type User = {
  name: string;
  isAdmin: boolean;
  age?: number;
};
```

## 문제2. 읽기 전용(readonly) 배열을 생성하고, 배열에 직접 값을 추가하거나 변경하려고 하면 오류가 발생해야 합니다.
```javascript
const numbers: readonly number[] = [];
```

## 문제3. 주어진 문제 1,2 번을 푸시오
### 3.1 상품 이름과 가격만을 포함하는 새로운 배열을 생성하는 함수를 작성하세요.
```javascript
function getProductNamesAndPrices(
  products: [string, number, boolean][]
): [string, number][] {
  return products.map(([name, price]) => [name, price]);
}
```
### 3.2 재고가 있는 상품만 포함하는 배열을 반환하는 함수를 작성하세요.
```javascript
function getAvailableProducts(
  products: [string, number, boolean][]
): [string, number, boolean][] {
  return products.filter(([, , isAvailable]) => isAvailable);
}
```

## 문제4. 사용자 정보를 업데이트하는 함수를 작성하세요. 나이가 제공되지 않으면 기본값으로 18을 사용하세요
```javascript
type User = {
  name: string;
  age?: number;
};

function updateUser(user: User): User {
  return {
    name: user.name,
    age: user.age ?? 18,
  };
}
```

## 문제5. 아래와 같은 데이터 구조를 사용하여 특정 카테고리에 해당하는 상품의 이름을 출력하는 함수를 작성하세요.
```javascript
function getProductsByCategory(category: string): string[] {
  return products
    .filter(product => product.category === category)
    .map(product => product.name);
}
```