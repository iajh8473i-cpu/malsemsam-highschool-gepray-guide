# DESIGN.md — 맑은샘광천교회 고등부 장소 정보 페이지

## 1. 목적
교사용 장소 정보 페이지. 운영 매뉴얼이 아니라, 광은기도원 전체와 고등부 실제 사용공간(3번 비전센터/비젼센타)을 모바일에서 빠르게 이해하게 한다.

## 2. 사용자
- 고등부 교사: 이동 중 Telegram 링크로 확인, 모바일 우선.
- 답사/준비 담당자: 식당·숙소·집회공간·확인사항을 빠르게 찾음.

## 3. 톤
따뜻하고 실용적인 교회 자료. 과도한 랜딩페이지/AI 카드뉴스 느낌 금지. 사진 중심, 짧은 문장, 확인 필요 항목은 명확하게 표시.

## 4. 시각 토큰
- Font: NanumSquareRound, system fallback.
- Background: warm cream `#fbf6ea`, paper `#fffdf8`.
- Ink: deep green/charcoal `#172417`, body `#384437`.
- Primary: forest green `#244c32`, leaf `#4f7f55`.
- Accent: warm clay `#bd6f43`, amber `#f5b55f`.
- Radius: 18–34px, soft card shadows only.
- Typography: mobile h1 clamp 36–62px, body 16px minimum, captions 12–13px.

## 5. Layout rules
- Mobile first: single column, sticky horizontal nav, horizontal photo strips.
- Desktop: hero two columns, content cards in 2/3 columns only where readable.
- Touch targets 44px+ for nav chips and links.
- No horizontal overflow except intentional photo/table scroll areas.

## 6. Components
- Hero: photo + dark gradient + concise thesis.
- Quick facts: compact cards with strong numeric labels.
- Section head: eyebrow + h2 + explanatory line.
- Cards: paper surface, left accent only for primary place cards/warnings.
- Photo strip: snap scrolling, visible caption overlay, mobile scroll hint.
- Checklist: rounded white item + square checkbox.

## 7. QA criteria
- 375px, 768px, 1280px render without horizontal clipping.
- Map labels not cut off on mobile.
- Public URL returns updated version marker.
- Keywords present: `v2.0`, `비전센터`, `장소 정보`, `모바일`.
- Stale operational-frame keywords absent where relevant: `교사 역할`.
