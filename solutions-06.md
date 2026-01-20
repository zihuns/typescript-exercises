# 문제은행 6강 - 유니온 타입
## 문제 1. 다양한 데이터 타입을 입력받아, 입력에 따라 다른 처리를 수행하는 함수를 작성하세요.
```javascript
function processInput(
  input: number[] | string[] | { message: string }
): number | string {
  if (Array.isArray(input)) {
    if (input.length === 0) return 0;

    if (input.every(el => typeof el === "number")) {
      return input.reduce((sum, num) => sum + num, 0);
    }
    if (input.every(el => typeof el === "string")) {
      return input.join("");
    }
  }

  if ("message" in input) {
    return input.message.toUpperCase();
  }

  throw new Error("지원하지 않는 입력 타입입니다.");
}
```

## 문제2. 다음 조건을 만족하는 코드를 작성하세요.
```javascript
class Car {
  constructor(public brand: string) {}
}

class Bike {
  constructor(public type: string) {}
}

function processVehicle(vehicle: Car | Bike): string {
  if (vehicle instanceof Car) {
    return vehicle.brand.toUpperCase();
  }

  if (vehicle instanceof Bike) {
    return `Bike: ${vehicle.type}`;
  }

  throw new Error("알 수 없는 차량 타입입니다.");
}
```
## 문제3. in을 활용한 사용자 관리
```javascript
function processUser(user: Admin | User): string {
  if (user.type === "admin") {
    return user.permissions.join(",");
  }

  if (user.type === "user") {
    return user.email;
  }

  throw new Error("알 수 없는 사용자 타입입니다.");
}
```
## 문제 4. 아래와 같은 유니온 타입을 처리하는 함수를 작성하세요.
```javascript
function isRectangle(shape: unknown): shape is Rectangle {
  return (shape as Rectangle).width !== undefined && (shape as Rectangle).height !== undefined
}

function calculateArea(shape: Rectangle | Circle): number {
  if (isRectangle(shape)) {
    return shape.width * shape.height;
  }

  return Math.PI * shape.radius ** 2;
}
```
## 문제5. 유니온 타입의 문제점과 해결 방법
```javascript
function calculateArea(shape: Shape): number {
  switch (shape.type) {
    case "square":
      return shape.side * shape.side;

    case "circle":
      return Math.PI * shape.radius ** 2;

    default:
      const _exhaustive: never = shape;
      return _exhaustive;
  }
}
```