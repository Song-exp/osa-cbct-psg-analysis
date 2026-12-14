# OSA CBCT·PSG 분석 파이프라인

폐쇄성 수면무호흡(OSA) 환자의 CBCT 3D 영상에서 두개안면·기도 계측을 자동으로 구하고, 수면다원검사(PSG) 원신호·판독 결과와 연결해 분석하는 연구 코드입니다. 연구는 진행 중입니다.

## 이 저장소에 있는 것과 없는 것

공동 연구의 작업 저장소에서 **코드만** 골라 낸 공개용 스냅샷입니다.

- 있는 것: 제가 작성한 Python 코드 124개 파일(`python/`)과 실행용 배치 파일.
- 없는 것: 환자 데이터(DICOM, PSG 원신호, 엑셀), 계산 결과물, 환자별 검토 기록과 보고서, 연구 노트, 선행연구 PDF, 연구실에서 받은 MATLAB 원본 코드, 공동 작업자가 작성한 스크립트.
- 환자 번호나 개별 측정값이 들어 있던 스크립트는 통째로 빼거나 해당 부분을 지웠습니다. 테스트 코드의 `P_1`, `P_2`, `P_7`은 임시 폴더에 만드는 가짜 자료의 이름입니다.
- 일부 주석은 공개하지 않은 문서(`docs/...`)나 빠진 스크립트를 가리킵니다.

데이터가 없으므로 이 저장소만으로는 파이프라인을 실행할 수 없습니다. 구조와 구현 방식을 보여 주는 용도입니다.

## 파이프라인 개요

```
CBCT DICOM ──> NRRD 변환 ──> 자동 랜드마크·분할 ──> 머리 좌표계·FH 보정 ──> 골격·기도 계측 ──┐
                                                                                              ├─> 피처 생성 ──> 회귀·검증
PSG 원신호(EBM/NDF/EDF)·판독 이벤트 ──> 공통 구조로 읽기 ──> 요약 지표 ────────────────────────┘
```

## 구성

| 위치 | 내용 |
|---|---|
| `python/osa/` | 공통 패키지. PSG 원신호 읽기(`psg_read.py`: EBM·NDF·EDF), 판독 이벤트·수면단계(`psg_events.py`), 그래프(`psg_plot.py`), CBCT DICOM 읽기(`cbct.py`), 랜드마크 기반 머리 좌표계와 세팔로 계측(`ceph.py`), 분할 윤곽으로 정중 랜드마크 보정(`refine.py`), 일괄 처리와 HDF5 저장(`batch.py`) |
| `python/export_nrrd.py`, `run_*.py` | DICOM을 NRRD로 내보내고, 공개 모델(ALI-CBCT 랜드마크, AMASSS·TotalSegmentator·치아 분할)을 3D Slicer 없이 실행 |
| `python/cbct_patient_pipeline.py` | 환자별로 중단 후 이어서 돌릴 수 있는 CBCT 계측. 입력 해시로 캐시하고 QC 실패 값은 내보내지 않음 |
| `python/cbct_*.py` | 계측 규칙. FH 기준점 이상값 대체(`cbct_fh_repair.py`), 후두개곡 검출(`cbct_eb_detect.py`), 최소 기도 단면적(`cbct_pmca.py`), 비강·인두 기도 부피(`cbct_nav.py`, `cbct_pav.py`), 랜드마크 후보 앙상블과 검수 화면 |
| `python/shape_*.py`, `roi_centroid_pca.py` | 형태 분석. CPD 정합으로 대응점을 만든 통계적 형태모델(`shape_ssm.py`), 부위별 형태 벡터와 PCA |
| `python/build_features.py`, `osa_*.py` | 계측값에서 파생 피처를 만들고(`build_features.py`), 골격 → 기도 → OSA 관계를 단계별로 실험(`osa_experiments.py`), 고정한 정의로 추가 환자 검증(`osa_validate_holdout.py`) |
| `python/viewer_app.py`, `qc_viewer.py` | PSG 그래프와 CBCT 단면·3D를 보는 GUI, 분할 결과 QC 뷰어 |
| `python/test_*.py` | `unittest` 기반 단위 테스트 12개 파일. 합성 자료로 계측 규칙과 파이프라인의 캐시·재개 동작을 확인 |

## 환경

Python 3.14, Windows 기준입니다. 의존 패키지는 `requirements.txt`에 버전을 고정해 두었습니다.

```
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
```

자동 랜드마크와 분할은 외부 코드(`third_party/`)와 모델 가중치(`models/`)가 필요하며, 둘 다 저장소에 포함하지 않았습니다. 각 `run_*.py` 첫머리에 코드와 모델을 놓는 위치가 적혀 있습니다.

## 환자 번호 다루기

- 스크립트는 환자 번호를 명령줄 인자로 받습니다. 예: `python export_nrrd.py 1 2 3`
- 파일럿 대상 번호는 코드에 두지 않고 환경변수로 받습니다. 예: `OSA_PILOT_IDS=1,2,3`
- 원본 데이터와 결과 폴더(`Data/`, `Result_py/`)는 `.gitignore`로 막아 두었습니다.
