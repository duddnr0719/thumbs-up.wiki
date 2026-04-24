# 🏗️ Application Architecture

## 컴포넌트 구조
```mermaid
graph TD
    A["App.tsx<br/>(상태 관리)"] --> B["QuizHeader<br/>(제목 표시)"]
    A --> C["ProgressBar<br/>(진행률)"]
    A --> D["QuestionCard<br/>(단일 질문)"]
    A --> E["ResultCard<br/>(결과)"]
    E --> F["TraitsVisualization<br/>(트레이트 바)"]
    A --> G["LoadingState<br/>(로딩)"]
    A --> H["Modal<br/>(답변 보기)"]
```

## 설계 원칙

### 1. 단일 책임 원칙 (SRP)

- 각 컴포넌트는 하나의 역할만 담당
- App.tsx: 상태 관리만
- 나머지: UI 렌더링만


### 2. 관심사 분리

```
상태 관리 (App.tsx)
↓
UI 컴포넌트 (components/)
↓
스타일 (App.css)
```

## 상태 관리 구조

```javascript
{
  quiz: QuizResponse, // 퀴즈 데이터
  result: AIResult, // AI 결과
  quizStep: 'loading' | 'quiz' | 'result' | 'error',
  currentQuestion: number, // 현재 질문 (0-9)
  answers: { [key]: value }, // 선택 기록
  error: string, // 에러 메시지
  isSubmitting: boolean, // 제출 중
  showAnswersModal: boolean // 모달 표시
}
```

## 개선 전후 비교

| 항목       | 이전   | 현재 | 개선도 |
| ---------- | ------ | ---- | ------ |
| 파일 수    | 1개    | 7개  | +600%  |
| 코드 라인  | 500    | ~250 | -50%   |
| 복잡도     | 높음   | 낮음 | ⬇️     |
| 유지보수성 | 어려움 | 쉬움 | ⬆️     |

## 데이터 흐름

```
1. 앱 시작 → GET /api/quiz/ → Quiz 데이터 로드
2. QuestionCard 렌더링 (currentQuestion 기반)
3. 사용자 선택 → answers 상태 업데이트
4. 다음/이전 클릭 → currentQuestion 변경
5. 결과 보기 → POST /api/submissions/
6. ResultCard 렌더링 (result 데이터 기반)
```