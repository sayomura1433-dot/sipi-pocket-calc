# SI/PI 포켓 계산기

신호·전력 무결성(SI/PI) 실무용 계산기입니다. 단일 `index.html` 파일이라 **오프라인에서도 동작**하며, 모바일 브라우저에서 바로 쓸 수 있습니다.

**웹에서 열기 → https://sayomura1433-dot.github.io/sipi-pocket-calc/**

## 기능

- **임피던스**: Microstrip / Stripline / 차분쌍, 메쉬 그라운드 근사, 선폭 역산, RDL 미세 선폭 모드
- **손실**: 도체손실(Wheeler 증분 인덕턴스) · 유전손실 · 표면 거칠기 보정, 주파수 스윕 차트
- **Via · TSV**: 비아 L/C, TSV 신호·전원·IR Drop, S:G 비율, 캐스케이드 합산
- **크로스토크**: NEXT/FEXT, 포화 길이, 3W 규칙
- **Stub · Skew**: λ/4 공진, 상승시간↔대역폭, 길이↔지연
- **PDN**: Target Impedance, **주파수별 Z_target(f) 마스크(평탄 → +20 dB/dec)**, **TDP 기반 ΔI 자동 산출 · AC/DC 예산 분리**, **칩-패키지 반공진 f_cp**, 커패시터 조합 |Z(f)| 합성, SSN, 디캡 배치 반경, 평면 공진, 전원 비아
- **채널**: 규격별 손실 예산 대조, TDR·아이 다이어그램, 규격 판정
- **S-파라미터**: Touchstone(.s2p/.s4p) 뷰어, 최대 6개 비교, 스미스 차트
- **dB · VSWR**, **수식 도감**(기호 · 물리적 이해 · 보드에서의 의미)

## 참고

계산은 공개 문헌의 닫힌 형태 근사식(IPC-2141, Hammerstad–Jensen, Wheeler, AN-905 등)을 사용합니다. 최종 값은 2D/3D solver로 확인하세요.
