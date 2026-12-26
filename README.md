# 사진 정리함

**마지막 조각에서 실패해도 처음부터 보내지 않도록**

[전체 프로젝트](https://github.com/sukwon2000k/developer-portfolio)　·　[검증 기록](https://github.com/sukwon2000k/phot-auto-sort-web/blob/main/VALIDATION.md)　·　[PDF 19쪽](https://sukwon-dev.broaddeer.chatgpt.site/assets/sukwon-portfolio.pdf#page=19)

| 개인 | FastAPI · PyTorch |
| --- | --- |
| **담당** | 사진 분류 모델 조정과 분할 업로드·원본 선택 구현 |
| **재전송** | 52.7 MiB 파일의 두 번째 전송에 503 오류를 내자 실패한 2.7 MiB만 다시 전송됐습니다. |

여행 사진에서 음식 사진만 따로 모으고 싶었습니다. 셀카와 풍경 사이에서 한 장씩 찾는 게 번거로워 ZIP으로 묶었더니, 이번엔 용량이 커서 업로드가 되지 않았습니다.

| 분할 업로드 진행률 | 분류 후 선택한 사진 |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/sukwon2000k/developer-portfolio/main/screens/up.webp" width="427" alt="분할 업로드 진행률"> | <img src="https://raw.githubusercontent.com/sukwon2000k/developer-portfolio/main/screens/choices.webp" width="427" alt="분류 후 선택한 사진"> |

## 사용 순서

1. 사진과 ZIP을 선택하고 분할 전송 진행률을 확인합니다.
2. 분류가 끝나면 사진을 검토하고 필요한 원본만 골라 ZIP으로 받습니다.

## 전송이 중간에 끊겼을 때

여행 사진을 한데 모은 ZIP이 전송 한도를 넘어갔습니다. 다시 보내는 동안 어디서 실패했는지도 알기 어려웠습니다.

브라우저가 50 MiB씩 나눠 보내고 서버가 조각을 확인해 원본을 복원합니다. 전송이 실패하면 해당 조각만 다시 보냅니다. 분류 결과는 사용자가 확인한 뒤 원본을 골라 받습니다.

### 선택한 원본이 끝까지 유지되는지

음식으로 고정한 테스트 사진 62장 중 한 장을 제외했습니다. 페이지를 오간 뒤 내려받은 ZIP에도 61장만 남았습니다. 이 테스트는 선택 상태를 확인한 것이며 모델의 분류 정확도를 나타내지는 않습니다.

## 분류가 끝나면 무엇을 확인하나요?

음식·인물·풍경의 장수를 보고 원하는 분류를 엽니다. 음식과 사람이 함께 찍힌 사진은 결과가 기대와 다를 수 있어, 다운로드 전 원본 목록에서 직접 제외할 수 있습니다. 52.7 MiB 전송 테스트에서는 마지막 요청을 실패시킨 뒤 2.7 MiB 조각만 다시 전송했습니다.

<p><img src="https://raw.githubusercontent.com/sukwon2000k/developer-portfolio/main/screens/classes.webp" width="656" alt="분류별 사진 장수와 검토 화면 진입"></p>

## AI 활용 · 이미지 분류와 전이학습

사전 학습된 EfficientNetV2-L의 분류층을 음식·풍경·인물 세 종류에 맞춰 바꿨습니다. 음식과 사람이 함께 찍힌 사진은 결과를 보고 직접 고를 수 있게 했습니다.

## 사용 기술

| 구분 | 도구와 기술 | 어디에 썼는지 |
| --- | --- | --- |
| 웹 화면 | React · JavaScript · Vite | 업로드 진행률과 분류된 사진을 보여 주고 내려받을 대상을 고릅니다. |
| 백엔드 | Python · FastAPI · Uvicorn | 사진과 ZIP 파일을 50 MiB 단위로 받아 실패한 조각만 다시 받습니다. |
| 파일 저장 | 서버 파일 시스템 · ZIP | 받은 조각을 합쳐 분류하고, 사용자가 선택한 원본을 다시 묶습니다. |
| 사진 분류 | PyTorch · EfficientNetV2-L · Pillow | 이미지를 모델 입력에 맞게 읽고 사진 종류를 판별합니다. |
| 테스트 | Vitest · Testing Library · jsdom | 분류 결과를 검토하고 선택하는 화면을 테스트합니다. |

## 코드와 자료

[분할 전송](frontend/src/api.js) · [조각 복원](app/services/chunks.py) · [분류 모델](app/services/predictor.py) · [선택 화면](frontend/src/ResultReview.jsx) · [검증 기록](VALIDATION.md)

## 실행하기

PyTorch와 torchvision을 설치한 환경에 학습 가중치가 필요합니다. `.env`의 `MODEL_PATH`를 지정한 뒤 [서버 준비](WEB_README.md)를 참고하세요. 화면 빌드가 없다면 `frontend`에서 `npm install` 후 `npm run build`를 실행합니다.

```sh
python -m pip install -r requirements-web.txt
python -m uvicorn app.main:app --env-file .env --host 127.0.0.1 --port 8000 --workers 1
```

브라우저에서 http://127.0.0.1:8000 을 엽니다.
