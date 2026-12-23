# 콕 + 통합공부판

**수업 중 버튼 하나로 방금 들은 구간을 AI에게 묻고, 과목별 공부 자료를 한 화면에서 보는 웹앱이에요.**

Grok Bot 빌드데이(해커톤)에서 만들었어요. 설치와 로그인 없이 [바로 열어 볼 수 있어요](https://cyc53233-coder.github.io/kok-studyhub/).

## 화면 세 개
| 화면 | 하는 일 |
|---|---|
| [콕](https://cyc53233-coder.github.io/kok-studyhub/kok/) | 숫자 키 1~4로 중요, 모르겠음, 구간 시작, 시험 나올 듯을 표시하고 답을 받아요 |
| [실험실](https://cyc53233-coder.github.io/kok-studyhub/kok/lab.html) | 슬라이더로 값을 바꾸며 개념을 확인하는 화면이에요 |
| [통합공부판](https://cyc53233-coder.github.io/kok-studyhub/hub/) | 과목, 계획, 문제, 오답, 메모를 모아 봐요 |

## 공개판에서 되는 것과 안 되는 것
- 답은 미리 넣어 둔 **예시 답**이에요. 실시간 AI 답은 연결돼 있지 않아요.
- 교재와 강의 자료는 저작권 때문에 넣지 않았어요. 공부판의 자료 링크 일부는 열리지 않아요.
- 통합공부판의 메모, 링크 추가, 파일 올리기는 서버가 있어야 저장돼요. 공개판에서는 저장되지 않아요.

## 내 컴퓨터에서 열기
```
git clone https://github.com/cyc53233-coder/kok-studyhub
cd kok-studyhub
python -m http.server 8000
```
브라우저에서 http://localhost:8000 을 열어요. 빌드 과정은 없어요.

## 내 것으로 바꾸기
- 과목, 시험, 링크: `hub/config.json`
- 실험실 장면: `kok/spec_schema.md`의 형식대로 JSON 작성
- 실시간 답: 자기 서버에 `/api/list`, `/api/dl`, `/api/presign/put`, `/api/done`을 만들어요. AI 키는 서버 비밀값으로만 두고 코드에 넣지 마세요.

## 라이선스
아직 정하지 않았어요. 코드를 가져다 쓰려면 먼저 이슈로 물어봐 주세요.
