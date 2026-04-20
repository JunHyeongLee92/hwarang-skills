---
name: ui-polish
description: >-
  UI 디테일 검사 스킬. 컴포넌트의 스타일 코드를 12가지 UI polish 테크닉 기준으로
  점검하고 개선점을 제안한다. TRIGGER when: 사용자가 디자인 검사, UI 검사, UI polish,
  디테일 점검을 요청할 때.
origin: user
---

# UI Polish — 디자인 디테일 검사

## 사용법

```
/ui-polish [파일 경로 또는 컴포넌트명]
```

인자 없이 호출하면 현재 작업 중인 UI 컴포넌트를 자동 감지한다.

## 검사 기준 (12가지 테크닉)

### 1. Text Wrapping — 텍스트 균등 배분
- 여러 줄 텍스트(헤딩, 설명)에 `text-wrap: balance` 또는 RN에서 동등한 처리가 되어 있는지 확인

### 2. Concentric Border Radius — 동심원 둥근 모서리
- 중첩 요소에서 **바깥 radius = 안쪽 radius + padding**인지 확인
- 예: outer 16px, padding 8px → inner 8px

### 3. Animate Icons Contextually — 아이콘 상태 전환 애니메이션
- 상태 변경 아이콘에 opacity/scale/blur 전환이 있는지 확인
- 단순 교체보다 전환 효과 권장

### 4. Make Text Crispy — 텍스트 선명도
- 웹: `-webkit-font-smoothing: antialiased` 적용 여부
- RN: 폰트 렌더링 관련 설정 확인

### 5. Tabular Numbers — 고정폭 숫자
- 실시간 변하는 숫자 UI(카운터, 가격, 타이머, 도착 시간)에 `fontVariant: ['tabular-nums']` 적용 여부
- 미적용 시 숫자 변경마다 레이아웃 흔들림 발생

### 6. Interruptible Animations — 중단 가능한 애니메이션
- 사용자 인터랙션(호버, 토글, 탭)에는 transition(중단 가능) 사용
- 시퀀스 애니메이션에는 keyframe 사용
- RN: `withTiming` + `cancelAnimation` 패턴 확인

### 7. Staggered Entering Elements — 순차 진입 애니메이션
- 리스트/그리드 진입 시 개별 요소에 stagger delay가 있는지 확인
- 전체를 한 번에 애니메이션하면 어색함

### 8. Subtle Exit Animations — 부드러운 퇴장 애니메이션
- 퇴장 모션이 진입보다 작은 움직임/짧은 duration인지 확인
- 큰 퇴장 모션은 시각적으로 거슬림

### 9. Optical Alignment — 광학 정렬
- 아이콘 + 텍스트 버튼에서 기하학적 정렬 vs 시각적 정렬 차이 확인
- 한글 배지, 삼각형 아이콘 등에서 1~2px 수동 보정 필요 여부
- `letterSpacing`, `paddingLeft` 미세 조정

### 10. Shadows Over Borders — 그림자 > 보더
- 단색 border 대신 layered shadow 사용 여부
- RN 패턴: `shadowColor` + `shadowOffset` + `shadowOpacity` + `shadowRadius`
- 선택/활성 상태에서 shadow glow, 비활성에서 border 유지 패턴 권장

### 11. Image Outlines — 이미지 윤곽선
- 이미지에 `outline` 또는 미세 border가 있는지 확인
- 밝은 이미지가 흰 배경에 녹아드는 현상 방지

### 12. Consistent Spacing — 일관된 간격
- 컴포넌트 내 margin/padding이 베이스 단위(4px, 8px, 12px, 16px 등)로 통일되어 있는지
- 임의 값(7px, 13px, 22px 등) 사용 여부 점검

## 실행 절차

1. **대상 파일 읽기** — 지정된 컴포넌트 또는 관련 스타일 파일을 Read
2. **체크리스트 순회** — 12가지 테크닉 각각에 대해 해당 여부 판단
3. **리포트 출력** — 아래 형식으로 결과 보고

## 리포트 형식

```
UI POLISH 검사 결과
==================
대상: [파일명 또는 컴포넌트명]

| # | 테크닉 | 상태 | 비고 |
|---|--------|------|------|
| 1 | Text Wrapping | PASS / WARN / N/A | 설명 |
| 2 | Concentric Radius | PASS / WARN / N/A | 설명 |
| ... | ... | ... | ... |

개선 제안
---------
1. [구체적 파일:라인 + 수정 제안]
2. ...
```

- **PASS**: 적용 완료 또는 이미 적절
- **WARN**: 미적용이며 개선 시 체감 품질 향상
- **N/A**: 해당 컴포넌트에 적용 대상 없음

## 주의사항

- 검사만 수행하고, 코드 수정은 사용자 확인 후 진행
- 적용 대상이 아닌 테크닉은 N/A로 표시 (억지 적용 금지)
- RN 환경에서 CSS 전용 속성은 대응하는 RN 패턴으로 변환하여 제안
- 이 스킬은 위키 가이드 기반: /Users/junhyeong/workspace/obsidian-vault/wiki/guides/ui-polish-details.md
