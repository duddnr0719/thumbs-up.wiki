# 🧩 컴포넌트 가이드
```mermaid
flowchart TD
    App["App.tsx"]
    App --> QuizHeader
    App --> ProgressBar
    App --> QuestionCard["QuestionCard<br/>(또는 ResultCard)"]
    App --> Traits["TraitsVisualization"]
    App --> Loading["LoadingState"]
```

## 1. QuizHeader

### 목적

퀴즈 제목과 설명을 표시하는 헤더 컴포넌트

### Props

```typescript
interface Props {
  title: string;
  description: string;
}
```
`````

---

## 2. ProgressBar

### 목적

현재 진행률을 시각적으로 표시 (예: 3/10)

### Props

```typescript
interface Props {
  current: number; // 현재 질문 (1-10)
  total: number; // 전체 (10)
}
```

### 계산식

```
진행률 % = (current / total) * 100
```

### 애니메이션

- width 변화: 0.3s ease

---

## 3. QuestionCard

### 목적

단일 질문과 2개의 선택지를 표시

### Props

```typescript
interface Props {
  questionId: string;
  text: string;
  choices: Choice[];
  selectedChoiceId: string | null;
  onSelect: (choiceId: string) => void;
}
```

### 상태 관리

- 선택된 버튼: 배경색 변경 + 흰 글자

---

## 4. ResultCard

### 목적

AI 결과 표시 (강점, 주의점, 트레이트)

### Props

```typescript
interface Props {
  result: AIResult;
  traits: TraitsData;
  onRetry: () => void;
  onShare: () => void;
  onViewAnswers: () => void;
}
```

### 구성

- 헤더 (typeCode 배지 + 제목)
- 요약 (summary)
- 상세 (strengths/risks)
- 트레이트 시각화
- 액션 버튼 (3개)

---

## 5. TraitsVisualization

### 목적

4가지 트레이트를 진행률 바로 표시

### Props

```typescript
interface Props {
  builder: number; // 0-100
  planner: number;
  speed: number;
  stability: number;
}
```

### 그리드

- 2열 레이아웃
- 각 행: 이름 + 진행률 바 + 값

---

## 6. LoadingState

### 목적

로딩 중 상태를 표시

### Props

```typescript
interface Props {
  message: string;
}
```

### 애니메이션

- 스피너: 360도 회전 (0.8s linear)

````