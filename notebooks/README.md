# 분석 노트북 안내

처음에는 [`portfolio_summary.ipynb`](./portfolio_summary.ipynb)부터 읽으면 됩니다. 실행 결과를 저장해 두어, 개인정보가 담긴 원문을 열지 않고도 주요 집계와 해석의 한계, 이를 바탕으로 제안한 지원 제도를 살펴볼 수 있습니다.

| 노트북 | 역할 | 상태 |
|---|---|---|
| `portfolio_summary.ipynb` | 설문·텍스트 핵심 근거와 의사결정 요약 | 공개 집계로 전체 실행 가능 |
| `00_1차_데이터_탐색.ipynb` | 초기 데이터 구조·가설·모델 탐색 | 모델 비교와 시행착오를 포함한 작업 기록 |
| `01_메인_분석.ipynb` | 전처리·EDA·토픽·감정 분석의 전체 작업 과정 | Colab 기반 전체 분석 흐름 |
| `02_부정_토픽_모델링.ipynb` | 부정 게시글 LDA·BERTopic 탐색 | 최종 4토픽과 탐색용 3토픽 포함 |
| `03_감정_분류.ipynb` | KcELECTRA 수동 라벨 학습·전체 예측 | 비공개 원문과 저장 모델 필요 |

기존 노트북은 당시 코드와 분석 흐름을 보존하되, 개인 원문이 담긴 출력과 실행 번호는 과거 커밋에서도 제거했습니다. 학습 loss와 최종 토픽 등 공개 집계는 `data/derived/reported_evidence.json`과 대표 노트북에 보존했습니다. 프로젝트의 핵심 결과와 적용 범위는 [`../reports/ANALYSIS_EVIDENCE.md`](../reports/ANALYSIS_EVIDENCE.md)에서 한 번에 확인할 수 있습니다.
