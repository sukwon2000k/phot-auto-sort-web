# 사진 정리함 작업 안내

“거의 다 올린 여행 사진을 처음부터 다시 보내야 할까”라는 고민에서 출발한 사용 흐름을 유지한다.

기술은 React · JavaScript · Vite · Python · FastAPI · Uvicorn · 서버 파일 시스템 · ZIP · PyTorch · EfficientNetV2-L · Pillow · Vitest · Testing Library · jsdom를 사용한다.

실제 화면만 연결하고 팀 기여와 AI 활용 범위를 구분한다. 개인 정보, 비밀 키, 비공개 링크를 올리지 않는다. 문서 변경 시 기존 실행 절차와 테스트 기록을 보존한다.

## 실행과 확인

PyTorch와 torchvision을 설치한 환경에 학습 가중치가 필요합니다. `.env`의 `MODEL_PATH`를 지정한 뒤 [서버 준비](WEB_README.md)를 참고하세요. 화면 빌드가 없다면 `frontend`에서 `npm install` 후 `npm run build`를 실행합니다.

```sh
python -m pip install -r requirements-web.txt
python -m uvicorn app.main:app --env-file .env --host 127.0.0.1 --port 8000 --workers 1
```

브라우저에서 http://127.0.0.1:8000 을 엽니다.

`VALIDATION.md`의 서버와 프론트엔드 검증 절차를 따른다.
