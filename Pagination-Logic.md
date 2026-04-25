# 📖 페이지네이션 로직

## 왜 페이지네이션이 필요한가?

### 성능 문제 (페이지네이션 전)

- DOM 노드: 200+개 (10개 질문 전부 렌더)
- 메모리: 높음
- 렌더링 속도: 느림
- 사용자 경험: 길게 스크롤 필요

### 개선 (페이지네이션 후)

- DOM 노드: 50-60개 (1개만 렌더)
- 메모리: 최적화됨
- 렌더링 속도: 빠름 (60fps)
- 사용자 경험: 깔끔한 카드 전환

## 구현 방식

### 상태 변수

```javascript
const [currentQuestion, setCurrentQuestion] = useState(0) // 0-9
const [answers, setAnswers] = useState({}) // 선택 기록
````

### 렌더링 로직

```javascript
const question = quiz.questions[currentQuestion];
return <QuestionCard {...question} />;
```

### 사용자 플로우

```mermaid
flowchart LR
    A["Q1 화면"] -->|다음 클릭| B["Fade Out<br/>0.3s"]
    B -->|상태 업데이트| C["currentQuestion = 1"]
    C -->|state 변경| D["Q2 로드"]
    D -->|Fade In| E["Q2 화면<br/>표시"]
    
    style A fill:#90EE90
    style B fill:#FFB6C1
    style C fill:#87CEEB
    style D fill:#87CEEB
    style E fill:#90EE90
```

```
[Q1] → 사용자 선택 → [Q2] → ... → [Q10] → 결과 보기
```

### 버튼 상태

- 처음 질문: '← 이전' 비활성화
- 마지막 질문: '다음 →' → '결과 보기'

### 답변 유지

- 페이지 전환 후에도 답변은 유지됨
- \`answers\` 상태로 관리

## 결과 제출

### 단계

1. '결과 보기' 클릭
2. 모든 질문에 답했는지 검증 (10개 필수)
3. POST /api/submissions/ 호출
4. AI 결과 받음
5. ResultCard 렌더링

````