# 문제은행 11강 - 타입 활용하기
## 문제 1. 함수의 반환 타입만 추출하는 유틸리티 타입을 작성하세요.
1. 요구사항:
   - 타입 이름: ExtractReturnType<F>
   - 입력: 함수 타입 F
   - 출력: 함수의 반환 타입

2. 테스트 코드: <br>
함수 타입에 따라 반환 타입을 추출하세요.
```javascript
type ExtractReturnType<F> = /* 여기에 작성 */;

// 테스트 코드
type Test1 = ExtractReturnType<() => string>; // 기대 결과: string
type Test2 = ExtractReturnType<(x: number) => boolean>; // 기대 결과: boolean
type Test3 = ExtractReturnType<(x: number, y: string) => { id: number }>; // 기대 결과: { id: number }
```

## 문제 2. API 요청에서 들어오는 데이터의 형식에 따라 처리 로직이 달라집니다. 요청 타입에 따라 처리할 수 있는 데이터의 타입을 결정하세요.
1. 요구사항:
   - 요청 타입: "text", "json", "binary"
   - 각 요청 타입에 따른 데이터 형식:
     - "text" → string
     - "json" → Record<string, any> (객체)
     - "binary" → Uint8Array (바이너리 데이터)
   - 타입 이름: RequestData<T>
   - 요청 타입 T에 따라 위 데이터 형식을 반환

2. 함수 작성:
   - 함수 이름: processRequest
   - 입력: 요청 타입(T)과 데이터(RequestData<T>)
   - 출력: 데이터 처리 결과 (단순히 "Processed: [data]" 형태로 반환)
```javascript
type RequestData<T> = /* 여기에 작성 */;

function processRequest<T extends "text" | "json" | "binary">(
  type: T,
  data: RequestData<T>
): string {
  // 여기에 구현
}

// 테스트 코드
console.log(processRequest("text", "Hello")); // "Processed: Hello"
console.log(processRequest("json", { key: "value" })); // "Processed: [object Object]"
console.log(processRequest("binary", new Uint8Array([72, 101, 108, 108, 111]))); // "Processed: 72,101,108,108,111"
```