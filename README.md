# Mocco Mood Picker — 단톡방 상황별 LINE 스티커 매칭 웹도구 (프로토타입)

모꼬 스튜디오(Mocco Studio)의 LINE 스티커 세트를 **"지금 단톡방 분위기"** 기준으로 10초 안에 찾아 주는
단일 HTML 웹도구 프로토타입입니다. 서버·빌드·외부 요청 없이 `index.html` 파일 하나로 동작합니다.

- **파일**: `downloads/mocco-mood-picker/index.html` (약 589 KB, 단일 파일)
- **미리보기**: `downloads/mocco-mood-picker/preview/01-mobile-light-top.png`, `02-mobile-match-result.png`, `03-mobile-dark-catalog.png`
- **상태**: GitHub Pages 배포 완료 — https://kbs982879-maker.github.io/mocco-mood-picker/

## 기능

| 영역 | 내용 |
|---|---|
| 언어 토글 | `JA / EN / KO` (기본 `EN`, 상단 버튼으로 즉시 전환, 선택은 브라우저에 저장) |
| 기분·상황 칩 6개 | 야근·멘붕 / 무표정·귀찮음 / 응원·감사 / 애교·장난 / 2027 신년 / 폭소·격동 |
| 매칭 결과 | 베스트 매치 1세트 + 대안 2세트. 실제 스티커 얼굴, 1줄 실전 카피, `Animated APNG`/`Static` 배지, 64px 채팅창 미리보기, `Open in LINE Store →` 버튼 |
| 전체 카탈로그 | 판매 중인 LINE 세트 **17세트 전체** 그리드, 링크 복사 버튼 |
| 보조 링크 | BOOTH 디지털 팩 · Threadless · Mocco Studio 블로그 (푸터 1줄) |
| 테마 | 라이트/다크 토글 (기본은 시스템 설정, 선택 저장) |
| 반응형 | 320px~1200px, 모든 버튼·링크 터치 영역 ≥ 44px |
| 독립 실행 | 외부 CDN·웹폰트·네트워크 요청 0개. 더블클릭(`file://`)으로도 완전 동작 |

## 포함된 LINE 세트 (17세트, 2026-12-31 기준 판매 중)

URL은 모두 `https://line.me/S/sticker/<스토어 ID>` 형식이며, 2026-12-31에
`https://store.line.me/S/sticker/<스토어 ID>/en` 페이지의 제목을 직접 조회해 실재·제목 일치를 확인했습니다.
판매 상태 기준은 `memory/topics/emoticons/docs/line-sets.md` (2026-12-30 17:58, On Sale 17세트)입니다.

| 세트 | 종수 | 형식 | 스토어 ID | 제품 ID | LINE Store URL |
|---|---|---|---|---|---|
| Mocco Studio: Relaxed Capybara Work Life / 脱力カピバラの社畜ライフ | 24 | Static | 39059019 | 50523995 | https://line.me/S/sticker/39059019 |
| Haetal Capybara: Office Life / 해탈 카피바라의 직장생활 | 24 | Static | 38839139 | 50182330 | https://line.me/S/sticker/38839139 |
| Mocco Studio: Torotama's Melty Faces / とろたまのとろけ顔 | 24 | APNG | 39064581 | 50587422 | https://line.me/S/sticker/39064581 |
| Mocco Studio: Mokomaru Sheep 2027 / もこまる 動くひつじ お正月＆毎日（2027未年） | 24 | APNG | 39134573 | 50709542 | https://line.me/S/sticker/39134573 |
| Mocco Studio: Starry Black Cat Mame / まめのゆるゆる日和 | 16 | Static | 39109835 | 50573020 | https://line.me/S/sticker/39109835 |
| Mocco Studio: Fluffy Shimaenaga 2 / シマエナガ ふわふわ日和 2 | 16 | Static | 38928821 | 50321490 | https://line.me/S/sticker/38928821 |
| Mocco Studio: Cozy Otter / カワウソのぷかぷか日和 | 16 | Static | 38928783 | 50321277 | https://line.me/S/sticker/38928783 |
| HaetalCapybara: Cozy Red Panda / レッサーパンダのまったり日和 | 16 | Static | 38858442 | 50277986 | https://line.me/S/sticker/38858442 |
| Mocco Studio: Jelly Ghost Pururi / ぷるりのゆるぷる毎日 | 16 | Static | 38961497 | 50373842 | https://line.me/S/sticker/38961497 |
| Mocco Studio: Frog Kerobi / けろびのけろけろ日和 | 16 | Static | 39006063 | 50469160 | https://line.me/S/sticker/39006063 |
| HaetalCapybara: Fluffy Shimaenaga / シマエナガ ふわふわ日和 | 8 | Static | 38830355 | 50229835 | https://line.me/S/sticker/38830355 |
| Muniusa's Squishy Daily / むにうさのむにむに日和 | 16 | Static | 38937132 | 50416416 | https://line.me/S/sticker/38937132 |
| Mocco Studio: Musubin's Squishy Faces / むすびんのぷりぷり顔 | 24 | APNG | 39110705 | 50662062 | https://line.me/S/sticker/39110705 |
| Mocco Studio: Kinopi's Squishy Faces / きのぴのぷっくり顔 | 24 | APNG | 39065941 | 50623127 | https://line.me/S/sticker/39065941 |
| Mocco Studio: Purinnu's Wobbly Faces / ぷりんぬのぷるぷる顔 | 24 | APNG | 39134282 | 50695120 | https://line.me/S/sticker/39134282 |
| Mocco Studio: Tenten Typing Trio / 入力中のてんてん（セリフなし） | 24 | APNG | 39133633 | 50685450 | https://line.me/S/sticker/39133633 |
| Mocco Studio: Milk Tea Shiba Komugi / こむぎのもふもふ日和 | 16 | Static | 39058885 | 50522251 | https://line.me/S/sticker/39058885 |

심사 중(미판매) 세트 5종(호시노코·타코폰·푸니다코·마메 2·슈와리)과 이모지·테마는 카탈로그에 넣지 않았습니다.

### 추천 로직 (기분별 베스트 매치 + 대안 2)

| 기분 | 베스트 매치 | 대안 1 | 대안 2 |
|---|---|---|---|
| 야근·멘붕 | 카피바라 직장생활 (KO: 한국어판 38839139 / EN·JA: 일본어판 39059019) | 토로타마 | 푸루리 |
| 무표정·귀찮음 | 마메 | 토로타마 | 무스빈 |
| 응원·감사 | 레서판다 | 시마에나가 | 수달 |
| 애교·장난 | 시마에나가 2 | 케로비 | 무니우사 |
| 2027 신년 | 모코마루 | 시마에나가 2 | 텐텐 |
| 폭소·격동 | 토로타마 | 키노피 | 푸린누 |

각 카드의 이미지는 해당 기분에 맞는 실제 스티커(예: 마메의 "めんどっ", 토로타마의 폭소 얼굴)를 씁니다.

## 이미지·용량

- 추가 AI 이미지 생성 **0회**. 기존 제작 마스터 PNG(`work/<세트>/tmp/master-XX.png`, APNG 세트는 `tmp/anim/master-XX.png`)만 사용.
- 34장을 투명 여백 크롭 → 최대 256px WebP(q78) → base64 data URI로 HTML에 내장 (이미지 원본 약 394 KB).
- 파비콘은 카피바라 얼굴 64px PNG data URI.

## 소스 수정·재빌드

원본 데이터와 빌드 스크립트는 `work/mood-picker-build/`에 있습니다.

```bash
python3 work/mood-picker-build/build.py     # → downloads/mocco-mood-picker/index.html 재생성 (Pillow 필요)
```

- `data.py` — 세트 17종(이름·URL·커버/기분별 스티커 번호·설명), 기분 6종, 추천 매핑, 1줄 카피, 채팅 예시 문구, UI 문구(JA/EN/KO)
- `build.py` — 이미지 축소·WebP 변환, HTML 템플릿(CSS/JS 포함) 조립
- `qa.py` — Playwright 검증 + 미리보기 스크린샷 3장 재생성

## 배포 (GitHub Pages — 배포 완료)

`index.html`은 상대 경로 의존성이 없어 저장소 루트에 그대로 올리면 됩니다.

```bash
# 예시: 새 저장소 mocco-mood-picker 를 만들어 루트에 index.html + README.md 푸시
mkdir -p /tmp/mocco-mood-picker && cp downloads/mocco-mood-picker/index.html downloads/mocco-mood-picker/README.md /tmp/mocco-mood-picker/
cd /tmp/mocco-mood-picker && git init -b main && git add . && git commit -m "Add Mocco Mood Picker prototype"
gh repo create kbs982879-maker/mocco-mood-picker --public --source=. --push
# GitHub → Settings → Pages → Build and deployment: Deploy from a branch → main / (root)
# 공개 주소: https://kbs982879-maker.github.io/mocco-mood-picker/
```

배포 전에 확인할 것: 저장소 공개 범위(public), 사용할 계정(`kbs982879-maker`), 공개 주소(서브패스)에서의 동작.
배포 후 `index.html` 안의 링크는 모두 절대 URL이라 서브패스에서도 문제없습니다.

## 검증 결과 (2026-12-31, Playwright headless Chromium)

- JS 콘솔 오류·pageerror **0** (전체 테스트 동안)
- 자동 검사 **431개 통과 / 실패 0** (`work/mood-picker-build/qa-report.json`)
  - 초기 로드 시 외부 네트워크 요청 **0** (요청 1건 = `index.html` 파일 자체)
  - 정적 HTML의 외부 URL은 푸터 링크 3개(BOOTH·Threadless·블로그)뿐, `<script src>`·외부 CSS·웹폰트·CDN 없음
  - 3개 언어 × 6개 기분: 베스트 매치 세트·대안 2세트·제목·1줄 카피·배지·채팅 문구·href·`target="_blank" rel="noopener"` 전수 일치
  - 64px 채팅 스티커 실측 64.0px, 모든 이미지 로드(`naturalWidth > 0`)
  - 카탈로그: 17세트 전원, 17개 URL 모두 위 표의 판매 중 URL과 일치, APNG 배지 6개
  - 언어 토글(JA/EN/KO)·다크모드 토글·탭 전환·새로고침 후 언어/테마 유지(localStorage)
  - 링크 복사: 로컬 HTTP 서버에서 클립보드에 `https://line.me/S/sticker/39059019` 실제 입력 확인, 토스트·버튼 라벨 복귀 확인 (file:// 환경에서는 `execCommand('copy')` 폴백)
  - 가로 넘침 0px: 320/360/390/414/768/1024/1200px × 라이트·다크 × 3개 언어 × (기분 6종 + 카탈로그) = 294회 측정, 넘침·잘린 텍스트 0
  - 터치 영역 44px 미만 버튼/링크 0
- 스크린샷: 390×844(@2x) 3장
  - `01-mobile-light-top.png` — EN·라이트·기본 화면
  - `02-mobile-match-result.png` — KO·라이트·"애교·장난" 선택 결과
  - `03-mobile-dark-catalog.png` — JA·다크·전체 카탈로그

## 알려진 한계 / 메모

- 스티커 그림 안의 문구는 실제 판매 중인 스티커 언어를 그대로 씁니다(일본어판·한국어판). 카탈로그에서 각 세트의 언어판을 구분해 보여 줍니다.
- LINE 로그인·구매 연동은 없고, 모든 구매 버튼은 LINE Store 새 탭으로 연결합니다.
- 추천·카피는 편집용 초안이며, 문구를 바꾸려면 `work/mood-picker-build/data.py`의 `COPY`/`CHAT_MSG`를 수정해 재빌드하면 됩니다.
