# 손말잇기 AI

손말잇기의 수어 학습·추론 서버와 모델, 검증 결과를 관리하는 AI 전용 저장소입니다.

웹 프런트엔드는 [sonmalitgi-web](https://github.com/sonmal-itgi/sonmalitgi-web)에서 관리합니다.
기존 [중급 AI 저장소](https://github.com/sonmal-itgi/sonmalitgi-AI-Level-2)의 hands-only 실험 코드를 기반으로 구성했습니다.

## 유닛 5 모델

| 모델 | 학습 데이터 | 용도 |
|---|---|---|
| unit5.pt | REAL01~REAL12 | 문장 5개 분류 |
| unit5_words.pt | REAL01~REAL10 | 운전·천천히·빨리 단어 분류 |
| models/intermediate/best.pt | 기존 중급 단어 모델 | 중급 단어 평가 |

학습 산출물과 검증 재현 방법은 [output/README.md](output/README.md), 운영 방식의 검증 결과는 [실험 보고서](output/unit5_stream_validation/REPORT.md)에 정리했습니다.
AI Hub 수어 영상 데이터셋을 활용했습니다. 원본 데이터는 AI Hub에서 직접 확보해야 합니다.

## ⏱️ 고급 유닛 5 지연시간 실측

**2026-12-07 실제 웹캠과 운영 AI 서버를 연결해 측정했습니다.** 아래 값은 추정치가 아니라 해당 환경에서 관측한 시간입니다.
모델 계산시간과 사용자에게 예측이 도착하는 시간은 구분합니다.

### 측정 조건

- 실제 웹캠 640×480, 30fps와 Chrome을 사용했습니다. 녹화 영상 재생이나 가상 카메라를 사용하지 않았습니다.
- 목표 표현은 `SEN0009`(운전/천천히), 연결 경로는 `/ws/v1/word/evaluate`입니다.
- 전후 각각 최대 20초씩 3회 측정했습니다. 통과하면 해당 회차는 조기에 종료했습니다.
- 개선 전: 1,732프레임, 모델이 실제 분류한 예측 응답 138개. 개선 후: 1,474프레임, 분류 응답 133개입니다. 정답 개수나 참여자 수를 뜻하지 않습니다.
- 웹서비스의 실제 MediaPipe Worker·좌표 변환·전송 코드를 임시 측정 화면에서 사용했습니다. 운영 React 화면 자체를 직접 계측한 결과는 아닙니다.
- 원본 영상은 저장·전송하지 않고, 손 좌표만 기존 운영 AI 서버로 전송했습니다. 공개 내용에는 집계 수치만 포함합니다.

### 개선 전후 결과

| 항목 | 개선 전 평균 | 개선 후 평균 | 개선 후 P95 |
|---|---:|---:|---:|
| 손 랜드마크 추출 | 0.0299초 | 0.0299초 | 0.0399초 |
| 운영 서버 모델 처리 | 0.0038초 | 0.0034초 | 0.0054초 |
| 좌표 전송 → 운영 예측 응답 | 0.2635초 | 0.2767초 | 0.4227초 |
| 프레임 분석 시작 → 운영 예측 응답 | 0.2939초 | 0.3072초 | 0.4437초 |
| 첫 프레임 분석 → 첫 예측 응답 | 1.2533초 | 1.3209초 | 1.3935초 |
| 예측 결과 갱신 간격 | 0.3071초 | 0.2861초 | 0.3581초 |
| 지속 문제 관측 → 최초 피드백 표시 | 0.8343초 | 0.8435초 | 0.8583초 |

P95는 관측값의 95%가 이 시간 이내였다는 뜻입니다. 전체 사용자에 대한 보장값은 아닙니다.
피드백은 손 미검출·한 손 누락·화면 경계 문제의 **회차별 최초 표시**를 전후 각각 2건 집계했습니다. 손가락 수형 교정만의 지연 측정은 아닙니다.

- **결과 갱신 간격:** 0.3071초에서 0.2861초로 약 6.8% 줄었습니다.
- **개별 예측 응답:** 프레임 분석 시작부터 응답까지는 0.2939초에서 0.3072초로 늘었습니다. 전체 응답 지연이 개선됐다는 결론은 내리지 않습니다.
- **피드백:** 같은 문제가 0.8초 지속되는지 확인한 뒤 표시하므로, 약 0.83~0.84초에는 의도적인 대기시간이 포함됩니다.

카메라와 모델을 모두 준비하는 시간은 2.9376초에서 2.3754초로 관측됐습니다.
각각 1회 측정이며, 첫 추론 워밍업은 제외했습니다. 개선 전은 순차 준비시간의 합, 개선 후는 병렬 준비 시작부터 둘 다 완료된 시점까지입니다.

### 수치 해석과 적용 버전

- **모델 처리시간**은 서버의 전처리·모델 어댑터 호출·스레드 실행을 포함합니다. 이후 서버 규칙 판정과 인터넷 왕복은 이 값에 포함하지 않습니다.
- **좌표 전송부터 응답까지**는 인터넷 왕복뿐 아니라 서버 처리·규칙 판정·JSON 송수신 등을 포함합니다. 순수 네트워크 지연만의 값은 아닙니다.
- **약 0.30초**는 이미 수집한 동작 구간에 대한 응답시간입니다. 동작 시작부터 프레임을 모으고, 3회 연속 인식해 최종 통과하기까지의 전체 시간은 아닙니다.
- 손 랜드마크 계산시간 약 0.03초도 카메라 센서 노출부터 화면의 관절 점 표시까지 걸리는 전체 시간을 뜻하지 않습니다. 센서 자체 지연과 실제 화면 표시 완료 시점은 측정하지 않았습니다.
- 전후 촬영 동작·동작 단계별 표본 구성·인터넷 상태가 다릅니다. 무작위 교차 실험이 아니므로 변화가 코드 수정만의 효과라고 단정하지 않습니다.

측정한 프런트엔드는 카메라·모델 병렬 준비와 고급 전송 대기 완화를 적용한 [45f13b2](https://github.com/sonmal-itgi/sonmalitgi-web/commit/45f13b20bbe363bbd333007cc83a53047493d238)입니다.
AI 서버는 [e9339f9](https://github.com/YugyeongChoi/sonmalitgi-AI-Level-2/commit/e9339f966a1c24f87c711d7532269e3e9f7329ea) 버전으로 동일하게 유지했습니다.
서버 측 시간의 기록 방식은 [deployment/ai_server/main.py](deployment/ai_server/main.py)와 [metrics.py](deployment/ai_server/metrics.py)를 참고하세요.

이후 [2d79286](https://github.com/sonmal-itgi/sonmalitgi-web/commit/2d792861b9094485c08681485f651a10cb230906)에서 영상 프레임에 맞춘 처리와 오래된 관절 점 제거를 추가했습니다.
**위 표는 이 후속 수정 이후의 재측정값이 아닙니다.** 90ms는 오래된 좌표를 표시하지 않는 기준이며, 실제 지연시간이 90ms라는 뜻은 아닙니다.

## 운영 서버 실행

Docker 이미지는 저장소에 포함된 학습 가중치를 불러옵니다.

```sh
docker build -t sonmalitgi-ai .
docker run --rm -p 8080:8080 -e ALLOWED_ORIGINS=http://localhost:5173 sonmalitgi-ai
```

상태 확인은 /health, 웹 평가 연결은 /ws/v1/word/evaluate를 사용합니다.
운전/천천히와 운전/빨리는 단어 순서로 평가하고, 나머지 유닛 5 문장은 문장 모델로 평가합니다.

아래 내용은 기존 중급 모델 실험과 독립 데모의 기록입니다.

## 변경 사항

- 입력은 사람 기준 왼손 21점 + 오른손 21점의 `(T,42,3)` x/y/conf입니다.
- 기존 `(T,54,3)` 학습 데이터는 첫 42점만 잘라 사용합니다. 몸 좌표는 정규화에도 사용하지 않습니다.
- 목 원점·어깨너비 대신 클립 내 손목 중앙값을 원점으로, 손목~중지 MCP 거리 중앙값을 크기로 사용합니다.
- 손 위치 84개 + 손목 기준 손 모양 84개 + 손 존재 2개 = 170개 특징입니다.
- MediaPipe 깊이 z는 학습 데이터의 신뢰도 conf와 다릅니다. 서버가 x/y를 픽셀로 복원하고 검출 손의 conf를 1로 지정합니다. 깊이는 사용하지 않습니다.
- 새 체크포인트에는 `feature_schema=hands-xy-palm-v1`을 저장합니다. 원본 상체 체크포인트는 명시적으로 거부합니다.
- 브라우저 데모에서 PoseLandmarker를 제거했습니다. 외부 웹사이트의 손 검출 코드는 변경하지 않았습니다.
- 몸 기준 쉬는 손 구간 자르기를 제거했습니다. `KSL_SEGMENTER=none`만 지원합니다.

원본 word_dataset.py는 데이터 로딩·시간 보간 등의 공용 함수와 원본 참고용으로 남겨두었습니다.
현재 학습/추론의 특징 생성은 hands_dataset.py만 사용합니다.
서버 ml/hands_dataset.py와 루트 hands_dataset.py는 동일해야 하며 테스트에서 비교합니다.

## 설치와 학습 (저장소 루트)

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r ai_server/requirements.txt
pip install pytest
python train_word_lstm.py --words WORD1290 WORD1201 WORD1589 WORD1191 WORD1185 WORD1342 WORD1343 WORD1345 WORD1149 WORD1295 WORD1274 --epochs 60 --eval-every 10 --batch 16 --steps 2 --hidden 64 --layers 1 --out runs/hands_intermediate_experiment
python -m pytest tests -q
```

## 시험 결과 및 남은 검증

11단어, train 11개 / val 11개, seed 0, 위 설정으로 CPU에서 학습했습니다.
마지막 학습 정확도 100%, 검증 top-1 9/11(81.8%)입니다.
검증 오인은 오다→달리다, 알다→달리다였습니다. 이는 동일한 검증셋으로
모델을 선택한 결과이며 독립 테스트셋 점수가 아닙니다.
데이터가 극히 적고 원본은 OpenPose 데이터이므로 MediaPipe 웹캠 정확도를 의미하지 않습니다.
추가 촬영자·미지원 단어·무동작·손 미검출을 포함한 웹캠 검증이 필요합니다.
모델 점수는 동작 정확도 퍼센트가 아닙니다.

몸 기준 위치를 버려 서로 다른 수어가 비슷해질 수 있습니다.
이 전처리는 손 동작을 보존하지만 프레임 밖 신체 부위를 기준으로 한 위치를 복원하지 못합니다.
손 크기가 작거나 두 손이 교차할 때의 좌우 라벨 흔들림도 별도 확인해야 합니다.

## 독립 데모 서버

```sh
KSL_MODELS=word="$PWD/runs/hands_intermediate_experiment/best.pt" .venv/bin/python -m uvicorn app.main:app --app-dir ai_server --host 127.0.0.1 --port 8001
```

http://localhost:8001/demo/ 에서 손 모델만 실행합니다.
/health와 /lessons로 모델/지원 단어를 확인합니다. 기존 기본 경로의 best.pt는
상체 모델이므로 새 체크포인트를 명시해야 합니다.
웹캠 없이 서버 변환·추론을 확인하려면:

```sh
.venv/bin/python ai_server/tools/ws_smoke_test.py --npy data/word/clips/NIA_SL_WORD1290_REAL02_F.npy --target WORD1290 --url ws://localhost:8001/ws/practice
```

## 웹사이트와의 연결

이 서버의 `/ws/practice`는 녹화 전체를 받아 end에서 결과를 반환합니다.
웹사이트의 `/ws/v1/word/evaluate`는 최근 16프레임 슬라이딩 평가이므로
프로토콜이 다르며 URL만 바꿔서는 연결되지 않습니다.
`web_adapter.py`는 앞서 준비한 WORD_MODEL_ADAPTER 계약을 구현합니다.
전체 동작으로 학습한 모델을 짧은 윈도우로 사용할 때의 성능은 별도 검증해야 합니다.
어댑터는 검증 상태를 calibrated=False로 유지합니다. 중급 평가 서버는 별도의 연습 판정 규칙으로
목표 단어가 1위이고 점수가 0.5 이상이면 PASS, 다른 단어가 1위이고 0.5 이상이면 FAIL,
점수가 부족하면 RETRY, 손 검출이 없으면 CAPTURE_ERROR를 반환합니다.
PASS는 기존 웹사이트의 시청·진도 저장 흐름에 반영됩니다. 이 기준은 웹캠 성능 검증을 의미하지 않습니다.

웹사이트 서버의 가상환경에 이 저장소의 추론 의존성을 설치하고,
이 저장소 루트를 PYTHONPATH에 추가합니다. 웹사이트 저장소 루트에서:

```sh
PYTHONPATH=/절대경로/word-model WORD_MODEL_ADAPTER=web_adapter:create_model HANDS_WORD_CHECKPOINT=/절대경로/word-model/runs/hands_intermediate_experiment/best.pt uvicorn ai_server.main:app --port 8000
```

웹사이트 현재 프레임에 영상 해상도가 없으므로 어댑터는 안전하게 촬영 규격 확인을 요구합니다.
정확한 실제 영상 종횡비를 `HANDS_VIDEO_ASPECT`로 설정해야 합니다(예: 640×480이면 1.3333333333).
가로·세로 비율이 달라지면 이 값도 바꿔야 합니다. 장기적으로 프레임 메시지에 실제 해상도를 전달하는 것이 적절합니다.

수정 코드는 개인 포크의 hands-only 브랜치에 업로드했습니다.
https://github.com/YugyeongChoi/sonmalitgi-AI-Level-2/tree/hands-only
학습 데이터와 새 시험 가중치는 업로드 대상에서 제외합니다. 운영 웹사이트에는 배포하지 않았습니다.


## Railway 배포

루트 Dockerfile은 CPU 추론 환경을 만들고 공개 데이터의 중급 11단어를 빌드 중 재학습합니다.
새 가중치는 이미지에만 포함하며 GitHub에 업로드하지 않습니다.
런타임에는 기존 웹사이트 프로토콜 호환 패키지(deployment/ai_server)를 사용합니다.
`/ws/v1/evaluate`는 기존 일반 평가 경로, `/ws/v1/word/evaluate`는 손 전용 중급 경로입니다.
`ALLOWED_ORIGINS`를 프론트엔드 HTTPS Origin으로 설정합니다.
`/health`의 word_model_mode와 word_supported_ids로 모델 로드를 확인합니다.
프론트 VITE_WORD_AI_WS_URL에는 `wss://서버주소/ws/v1/word/evaluate`를 설정합니다.

웹사이트는 실제 image_width/image_height를 프레임에 포함합니다. 이 값이 있으면
HANDS_VIDEO_ASPECT 환경 변수를 설정할 필요가 없습니다.
사용자 영상/좌표는 저장하지 않으며, 시험 모델은 위 연습 판정 규칙을 사용합니다. 일반 평가 경로의 기존 검증 기준은 유지합니다.

## 유닛 5 학습 산출물

문장 및 단어 모델의 버전별 가중치, 학습 로그, 전처리 코드, 검증 보고서와 실시간 모의 평가 결과를 [output/README.md](output/README.md)에 정리했습니다.
