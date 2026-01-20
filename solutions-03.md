# 문제은행 3강- type, interface
## 문제 1. 사용자 정보를 나타내는 인터페이스와 타입을 작성하세요. 사용자 정보는 다음과 같은 구조를 가집니다
```javascript
// 인터페이스
interface UserInterface {
  id: number;
  name: string;
  email?: string;
}
  
// 타입
type UserType = {
  id: number;
  name: string;
  email?: string;
};
```

## 문제 2. 아래와 같은 구조를 나타내는 타입을 정의하고, 해당 타입을 기반으로 객체를 작성하세요.
```javascript
type User = {
  id: number;
  name: string;
  address: {
    city: string;
    zipCode: number;
  };
};

const user: User = {
  id: 1,
  name: "Alice",
  address: {
    city: "Seoul",
    zipCode: 12345,
  },
};
```
## 문제 3. 아래 조건에 따라 인터페이스를 확장하세요.
```javascript
interface User {
  id: number;
  name: string;
  email?: string;
}

interface Admin extends User {
  role: string;
}
```
## 문제 4. 아래 조건에 따라 type을 확장하세요.
```javascript
type Product = {
  id: number;
  name: string;
  price: number;
};

type DiscountedProduct = Product & {
  discount: number;
};
```
## 문제 5.아래 조건을 만족하는 인터페이스를 작성하고, 해당 타입을 기반으로 객체를 작성하세요.
```javascript
type Product = {
  id: number;
  name: string;
  price: number;
};

type Order = {
  orderId: number;
  products: Product[];
  totalPrice: number;
};
```
## 문제 6. 아래 조건을 만족하는 타입과 인터페이스를 작성하고, 해당 타입을 기반으로 객체를 작성하세요.
```javascript
interface BaseUser {
  id: number;
  name: string;
}

type AdminUser = BaseUser & {
  role: string;
};

type GuestUser = BaseUser & {
  visitCount: number;
};
```