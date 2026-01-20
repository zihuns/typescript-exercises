# 문제은행 9강 - Record 타입
## 1. 전자상거래 플랫폼에서 지역 코드에 따른 배송비를 계산하는 로직을 작성하세요.
```javascript
// 배송비 데이터 정의
const shippingCosts: Record<RegionCode,number> = {
  US: 10,
  EU: 15,
  ASIA: 20,
  AFRICA: 25,
};

// 배송비 계산 함수 작성
function calculateShippingCost(region: RegionCode, costs: Record<RegionCode, number>): number {
  if (!(region in costs)) {
    throw new Error(`Unsupported region code: ${region}`);
  }
  return costs[region];
}
```
## 2. 학생들의 점수를 기록하고 평균 점수를 계산하는 문제입니다.
```javascript
// 학생 점수 데이터 정의
const scores: Record<string, number> = {
  Alice: 85,
  Bob: 92,
  Charlie: 78,
};

// 평균 점수 계산 함수 작성
function calculateAverageScore(scores: Record<string, number>): number {
  const total = Object.values(scores).reduce((sum, score) => sum + score, 0);
  return total / Object.keys(scores).length;
}
```
## 문제 3. 쇼핑몰에서 각 제품의 이름과 가격을 매핑하고, 특정 제품의 가격을 업데이트하는 기능을 구현하세요.
```javascript
// 제품 가격 데이터 정의
const prices: Record<string, number> = {
  Laptop: 1000,
  Phone: 500,
  Tablet: 300,
};

// 가격 업데이트 함수 작성
function updateProductPrice(
  prices: Record<string, number>,
  product: string,
  newPrice: number
): Record<string, number> {
 return { ...prices, [product]: newPrice };
}
```