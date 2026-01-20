# 문제은행 4강 - 고급타입
## 문제 1. 작업의 상태를 나타내는 enum을 작성하고, 상태에 따라 다른 메시지를 반환하는 함수를 작성하세요.
```javascript
enum TaskStatus {
  Pending,
  InProgress,
  Completed,
}

function getStatusMessage(status: TaskStatus): string {
  switch (status) {
    case TaskStatus.Pending:
      return "작업이 대기 중입니다.";
    case TaskStatus.InProgress:
      return "작업이 진행 중입니다.";
    case TaskStatus.Completed:
      return "작업이 완료되었습니다.";
  }
}
```

## 문제 2. 아래 조건에 따라 함수를 작성하세요.
```javascript
enum TaskStatus {
  Pending,
  InProgress,
  Completed,
  Failed,
}

function processTask(status: TaskStatus, input: unknown): string {
  if (typeof input !== "string") {
    throw new Error("입력값은 문자열이어야 합니다.");
  }

  switch (status) {
    case TaskStatus.Pending:
      return input.toUpperCase();

    case TaskStatus.InProgress:
      return input.toLowerCase();

    case TaskStatus.Completed:
      return `완료: ${input}`;

    case TaskStatus.Failed:
      throw new Error("작업이 실패했습니다.");
  }
}
```
## 문제 3. 아래 조건에 따라 코드를 작성하세요.
```javascript
// 로그 수준을 나타내는 enum
enum LogLevel {
  Info,
  Error,
  Debug,
}

// 로그 함수 타입
type LogFunction = (message: string, level: LogLevel) => void;

// 로그 함수 구현
const logMessage: LogFunction = (message, level) => {
  switch (level) {
    case LogLevel.Info:
      console.log(`[INFO] ${message}`);
      break;
    case LogLevel.Error:
      console.log(`[ERROR] ${message}`);
      break;
    case LogLevel.Debug:
      console.log(`[DEBUG] ${message}`);
      break;
  }
};
```
## 문제 4. 아래 조건을 만족하는 함수를 작성하세요.
```javascript
function processAny(input: any): string {
  return String(input);
}

function processUnknown(input: unknown): string | number {
  if (typeof input === "string") {
    return input.toUpperCase();
  }

  if (typeof input === "number") {
    return input * 10;
  }

  throw new Error("지원하지 않는 타입입니다.");
}
```