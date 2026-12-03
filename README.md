# 14주차 정책 개선 · 202412328 이승윤

## 실행 순서

1. 수업 저장소의 `Week14_Project/`에 `improve.ipynb`와 `tinytrack.py` 0.3.1을 두고 PyTorch, NumPy, pandas, matplotlib, ONNX, ONNX Runtime이 설치된 Python 커널을 선택한다.
2. `outputs/week11/`에 `my_policy_v3.onnx`와 `pilot_dr.pt`를, `outputs/week07/`에 `my_dataset_v2.npz`를 준비하고 `Week14_Project/`에서 노트북을 연다.
3. `NB_FAST`를 끈 상태로 준비 셀부터 순서대로 실행하고, 마지막 셀에서 배포 점검 PASS와 `outputs/week14/`의 확정 재평가 기록을 확인한다.

## 최종 레벨 점수

| 최종 정책 | L1 | L2 | L3 | L4 | L5 |
|---|---:|---:|---:|---:|---:|
| `v_start` | 87.2 | 29.2 | 44.5 | 27.1 | 13.8 |

배포 점검 PASS, CPU 지연 p99 0.776 ms (기준 33 ms 이하).

공개 트랙 A·B·C, 레벨별 랜덤 트랙 시드 101·202, 스타일 시드 7로 평가했다. 확정 재평가는 시드 0·1·2에서 각각 2에피소드로 실행했다.

밝기와 노이즈 랜덤화 실험은 탐색에서 L3가 33.5점에서 37.8점으로 올랐지만, L1이 87.4점에서 79.6점으로 7.8점 떨어져 시작 정책으로 되돌렸다. 실패 기록은 `experiments.csv`에 남겼다.

L3를 시드 0·1·2에서 각각 2에피소드로 짝비교했을 때, 랜덤화 후보는 시작 정책보다 세 시드 모두 낮았다 (44.5 < 45.8, 29.4 < 55.8, 12.9 < 32.0).

CSV에서 `v_start`는 11주차의 `my_policy_v3.onnx`를 가리킨다. 최종 배포본은 같은 모델을 `my_policy_best.onnx`로 저장했다.
