# TimeSeries · 시계열 분석

CSV·TXT 시계열 자료를 오프라인으로 탐색·모형화·예측할 수 있는 데스크톱 앱입니다.

## 주요 기능
- **Plot**: 원자료, 1·2차 일반 차분, 계절차분($\Delta_s, \Delta\Delta_s, \Delta^2\Delta_s$) 비교 및 인터랙티브 툴팁
- **SACF / SPACF**: 표본 자기상관·편자기상관, 3주기/4주기 프리셋 및 계절 시차 가이드
- **단위근 검정 (ADF)**: 일반·계절차분 대상 선택, `none` / `drift` / `trend` 모형 추천, AIC/BIC 시차 자동 선택
- **모형 식별 (ARIMA · Seasonal ARIMA)**:
  - 파일 업로드 즉시 계절 주기(`s`)·계절차분(`D`) 자동 감지 및 자동 적합
  - 곱셈형 $\text{ARIMA}(p, d, q)(P, D, Q)[s]$ 최대우도 추정, 후방이동연산자 모형식, 1단계 적합값 비교
  - Web Worker 기반 비계절 16개 / 계절 36개 후보 모형 병렬 비교
- **잔차 진단 & 예측**: `fitdf = p + q + P + Q` Ljung–Box 검정, 상태공간 기반 다단계 점예측 및 80%/95%/99% 예측구간
- **오프라인 로컬 처리**: 모든 파일과 계산은 로컬 기기 안에서만 처리되며 라이트/다크 모드를 지원합니다.

## 다운로드 및 실행
- **Windows 앱 설치**: [GitHub Releases](https://github.com/yuseong221/TimeSeriesApp/releases)에서 `TimeSeries_x.x.x_x64-setup.exe` (설치형) 또는 `TimeSeries-windows-x64-portable.zip` (무설치 실행형)을 내려받아 실행하세요.
- **브라우저 직접 실행**: `index.html`을 더블클릭해 바로 사용할 수도 있습니다.
