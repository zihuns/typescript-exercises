# 문제은행 5강 교차타입
## 문제1. 상품(Product)과 할인(Discount) 정보를 병합하여 새로운 타입을 정의하고, 할인 적용 후의 가격을 계산하는 함수를 작성하세요.
```javascript
type Product = {
  id: number;
  name: string;
  price: number;
};

type Discount = {
  discountPercentage: number;
};

function calculateDiscountedPrice(item: Product & Discount): number {
  return item.price * (1 - item.discountPercentage / 100);
}
```

## 문제2. 아래의 조건에 따라 복합 데이터를 처리하는 타입을 정의하고, 관련된 함수를 작성하세요.
```javascript
type ContactInfo = {
  phone: string;
  address: string;
};

type OrderInfo = {
  orderId: number;
  items: string[];
};

function printOrderSummary(order: ContactInfo & OrderInfo): string {
  return `Order ${order.orderId} (Phone: ${order.phone})`;
}
```
## 문제3. 사용자 프로필과 활동 기록 병합
```javascript
type Profile = {
  id: number;
  name: string;
  email: string;
};

type Activity = {
  lastLogin: Date;
  actions: string[];
};

function mergeUserData(
  profile: Profile,
  activity: Activity
): Profile & Activity {
  return {
    ...profile,
    ...activity,
  };
}

function getUserSummary(user: Profile & Activity): string {
  return `사용자 ${user.id} - ${user.name} (${user.email}) - 마지막 로그인: ${user.lastLogin.toISOString()}`;
}
```