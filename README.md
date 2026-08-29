# AI 에이전트를 위한 문서 관리하기 — 신명중 AI 바이브 교학공 9월 회차

AI가 내 업무를 알게 만드는 파일 두 가지(지침 파일과 스킬)를 만드는 회차입니다.

- 일시: 2026-09-02(수) 15:30
- 장소: 신명중학교 영어교과실(후관)
- 운영: 김헌용 · 왕선희

## 슬라이드 구성 (18장)

- 도입: 표지 → 세 갈래 → 매번 다시 설명하는 문제 → 1학기와의 차이 → 오늘 만들 파일 두 가지
- 1부 지침 파일: 지침 파일이란 → 워크스페이스 정하기 → 방법 1 인터뷰 → 실물 공개 → 방법 2 스스로 파악 → 두 방법 고르기 → 누적된 지침 파일
- 2부 스킬: 스킬이란 → 스킬 열세 가지 → 스킬 하나 뜯어보기 → 만드는 법
- 3부: 사례 나누기 → 오늘 정리와 다음 모임

## 조작

- `Enter` / `→` / `Space`: 다음 슬라이드
- `Backspace` / `←`: 이전 슬라이드
- `Home` / `End`: 처음 / 마지막
- 오른쪽 상단 스피커 버튼: 소리 켜기·끄기
- URL `?slide=N`: 특정 슬라이드 진입

## 파일

- `index.html` — 18개 슬라이드 단일 파일
- `_audio_data.js` — 효과음 base64 임베드 (`_build_audio.py`로 생성)
- `_build_audio.py` — `sfx/`와 `narration/`을 읽어 `_audio_data.js` 빌드
- `sfx/` — 슬라이드 전환 효과음 6종 (5월 회차 공용, `scroll-unroll`은 +5dB 보정)
- `narration/` — 내레이션 자리. 현재 비어 있음
- `.deck-check.json` — `lecture-deck` 검사 설정과 판정 기록

## 검사

```bash
python "C:\Users\pc\.claude\skills\lecture-deck\scripts\check_all.py" "9월 모임" --profile visual
```

HTML은 통과 상태입니다. 음성 검사는 내레이션을 만들지 않아 실패로 남아 있습니다.

판정 기록 2건(`.deck-check.json`)

- `external-resource`: Noto Sans KR을 구글 폰트에서 불러옵니다. 회선이 막히면 폰트 스택의 Malgun Gothic으로 떨어져 레이아웃은 유지됩니다.
- `label-override`: 소리 토글의 이모지는 `aria-hidden` 스팬 안에 있어 실제로 덮는 시각 텍스트가 없습니다.

## 콘텐츠 자산

원고·안내 메시지·참고자료는 `G:\내 드라이브\KHY\Lectures\2603~2611 신명중 AI 바이브 교원공동체\3. 회차별 모임\9월 모임\`에 있습니다.
