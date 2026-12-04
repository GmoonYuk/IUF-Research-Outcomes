# HI_model — AI 침수 예측 모형

| 항목 | 내용 |
| --- | --- |
| 담당 기관 | 금오공과대학교 |
| 단계 | 침수 예측 |
| 모형 버전 | v2 |
| 적용 범위 | 서울 도림천 유역 신림 배수분구 |
| 실행파일·결과 예시 | [cyber-hydrology/HI-urban-flood-model](https://github.com/cyber-hydrology/HI-urban-flood-model) |

HI 모형의 실행파일과 결과 예시는 [기관 저장소](https://github.com/cyber-hydrology/HI-urban-flood-model)에서 확인할 수 있습니다.

## 모형 개요

HI 모형은 강우 시계열만으로 유역 전체의 침수심 분포를 추론하는 딥러닝 기반 대리모형입니다.
도시침수 해석 모형 [HC-SURF](https://github.com/WaterKICT/KICT-UF) 의 해석 결과를 학습하여 물리 모형의 침수심을 근사하며, 10분 주기의 실시간 침수 예측에 사용합니다.

- 각 예측 시점에서 직전 2시간의 강우 이력을 CNN–GRU 로 요약하고, 계산영역 전체 격자의 침수심을 한 번에 출력합니다.
- 지형, 하수관망 등 유역 자료는 입력으로 받지 않으며, 학습한 유역의 고정 격자에 대해서만 침수심을 산정합니다.
- 계산에는 CPU 만 사용합니다.

## 입력

유역 대표 강우 시계열 CSV 한 개입니다. 시간 간격은 10분, 강우 단위는 mm/10분입니다.

```text
datetime,Precipitation
600,0
1200,0
1800,8.5
2400,13.2
```

- 시간 열은 초(`600`) 또는 날짜(`2022-08-08 19:00`) 형식입니다.
- 실시간 운영에서는 관측 강우와 예측 강우를 이어 붙인 37개 시점(약 6시간)을 사용합니다.

## 출력

| 구분 | 내용 |
| --- | --- |
| 시점별 침수심 | 강우 시계열의 각 시점에 대응하는 침수심 격자. 예: `HI_000600.asc`, `HI_20220808_1900.asc` |
| 최대 침수심 | 전 시점에서 셀별 최댓값을 취한 격자 `HI_max_depth.asc` |

- 형식은 ESRI ASCII Grid 이며 5 m 해상도, 546열 × 728행, EPSG:5186, 단위는 m 입니다.
- 기준값(기본 0.05 m)보다 얕은 침수심은 0 으로, 계산영역 밖의 셀은 NODATA(`-9999`)로 저장합니다.

## 실행

```text
flood_predict.exe --rainfall sample_input\rain_220808.csv --output results_220808
```

| 인자 | 의미 | 기본값 |
| --- | --- | --- |
| `--rainfall` | 강우 CSV 파일 (필수) | 없음 |
| `--output` | 결과 격자를 저장할 폴더 (필수, 없으면 생성) | 없음 |
| `--threshold` | 이 값(m)보다 얕은 침수심은 0 으로 저장 | `0.05` |
| `--scale` | 입력 강우에 곱하는 배율 | `1.0` |

실행 환경은 Windows 10/11 64-bit 이며 Python 을 따로 설치하지 않아도 됩니다.

## 실행파일 및 자료

| 구분 | 위치 |
| --- | --- |
| 실행파일 `HI_model_sillim_win64.zip` | [기관 저장소 Releases](https://github.com/cyber-hydrology/HI-urban-flood-model/releases) |
| 예시 강우 입력 (2022년 8월 8일) | [`sillim/sample_input/`](https://github.com/cyber-hydrology/HI-urban-flood-model/tree/main/sillim/sample_input) |
| 결과 예시 (최대 침수심 격자) | [`sillim/example_output/`](https://github.com/cyber-hydrology/HI-urban-flood-model/tree/main/sillim/example_output) |
| 사용 설명 | [기관 저장소 README](https://github.com/cyber-hydrology/HI-urban-flood-model#readme) |

## 연계

KlimaX10m 의 예측 강수장을 강우 입력으로 연계할 예정입니다.

## 이용 조건

[저장소 공통 이용 조건](../../README.md#이용-조건)을 따릅니다.
