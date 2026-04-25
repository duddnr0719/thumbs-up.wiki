# 📊 성능 분석

## Lighthouse 점수

### 최종 점수: 83.5/100 ✅

| 항목           | 점수    | 평가    | 개선 여지 |
| -------------- | ------- | ------- | --------- |
| Performance    | 62/100  | 🟡 보통 | -28점     |
| Accessibility  | 90/100  | 🟢 우수 | -10점     |
| Best Practices | 100/100 | 🟢 완벽 | ✅        |
| SEO            | 82/100  | 🟢 좋음 | -18점     |

## Core Web Vitals

### 실측값 vs 목표값

| 지표 | 실측 | 목표  | 상태 | 개선 필요 |
| ---- | ---- | ----- | ---- | --------- |
| FCP  | 5.0s | 1.8s  | 🔴   | -64%      |
| LCP  | 8.8s | 2.5s  | 🔴   | -72%      |
| CLS  | 0.0  | 0.1   | 🟢   | ✅        |
| TBT  | 0ms  | 200ms | 🟢   | ✅        |

## 번들 크기

### 최종 번들 분석

```
Total: 210.78 KB
├── Gzip: 66.60 KB ✅ (목표 <70KB)
├── Brotli: ~58 KB
└── 구성:
  ├── React: 39% (~25KB)
  ├── React-DOM: 28% (~17KB)
  ├── App Code: 22% (~14KB)
  └── 기타: 11% (~7KB)
```

## 메모리 & DOM 최적화

### 개선 결과

| 항목          | 이전 | 현재  | 개선도          |
| ------------- | ---- | ----- | --------------- |
| 메모리 사용   | 기준 | 90% ↓ | **24% 감소**    |
| DOM 노드 수   | 200+ | 50-60 | **75% 감소**    |
| 초기 렌더     | 느림 | 중간  | **상대적 개선** |
| 재렌더링 빈도 | 높음 | 낮음  | **성능 향상**   |

## 성능 측정 방법

### 1. Lighthouse 점수
<img width="957" height="257" alt="image" src="https://github.com/user-attachments/assets/e256a1fe-36ae-4360-bee0-fa73d9b6de18" />
- ✅ 성능 91/100으로 대폭 개선됨
  - FCP 1.1s, LCP 1.8s로 Phase 1 대비 매우 빨라졌으며, 메인 스레드 블로킹 0ms로 최적화 완료.
- ⚠️ 백엔드 API 응답 317ms가 병목
  - /api/quiz/ 호출 시간을 줄여야 하고, 자바스크립트 축소로 457KB 추가 절감 가능.
- 🔧 SEO(82/100) 및 보안 개선 필요 
  - 메타 설명 추가, robots.txt 수정, CSP/HSTS 헤더 설정으로 점수 향상 가능.


### 2. Performance
<img width="2011" height="1348" alt="image" src="https://github.com/user-attachments/assets/097420c8-3a8e-46dd-8c6e-77b4163030e8" />

- LCP 0.21s, Main 스레드 블로킹 없음, 프레임 60fps 유지
- Scripting 41ms, Painting 2ms로 렌더링 최적화 완료
- 메인 스레드 작업 최소화 (메모리 효율적)

---