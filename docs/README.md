# 반입맞춤 문서

처음 보는 분은 [서비스 소개](../README.md)와 [발표자료](presentation/presentation.pdf)를 먼저 보세요. 구현을 실행하려면 [로컬 실행 안내](getting-started.md)에서 시작할 수 있습니다.

## 서비스와 설계

| 문서 | 내용 |
|---|---|
| [시스템 구조](architecture.md) | 화면·API·엔진·데이터의 관계와 확정·전달 흐름 |
| [최적화 모형](../backend/engine/OPTIMIZATION.md) | 결정 변수, 제약, 우선순위와 최적성 판정 |
| [실험과 한계](evaluation.md) | 대표 시연·통제 평가·무작위 검사·실제 항차 실험 |
| [데이터 안내](data/README.md) | 실제·모의 자료, 검증 기록, 출처 |
| [v0.2 API 계약](development/v0.2/README.md) | 작업공간, 재계산, 확정, 기사 전달·응답 |
| [v0.1 공통 규격](development/v0.1/공통%20규격) | OpenAPI·JSON Schema·SQL과 초기 공통 계약 |

## 보고서·발표·대회 자료

| 자료 | 내용 |
|---|---|
| [보고서 PDF](report/final/report-public.pdf) · [편집 원고 HTML](report/final/report.html) | 11월 13일 제출 보고서. PDF는 제출본에서 접근 코드 한 곳만 가린 사본 |
| [발표 PDF](presentation/presentation.pdf) · [PPTX·영상 다운로드](presentation/README.md) | 11월 19일 제출한 최종본 |
| [대회 기록](competition/README.md) | 공식 명칭, 수상, 공고 HWP·당일 안내 PDF·학교 기사 |
| [자료 출처·파일 목록](artifacts.md) | 파일별 원본·공개 사본 구분, 해시, 큰 파일 보관 위치 |
| [시연·화면 자료](readme/README.md) | 기존 README의 시연 GIF와 앱 화면 |

## 실행·개발

- [로컬 실행](getting-started.md)
- [백엔드](../backend/README.md) · [프론트엔드](../frontend/README.md)
- [배포 구성](deployment/production.md): 대회 당시 구성과 설정 예시. 현재 서버 상태를 보증하지 않습니다.
- [기여 안내](../CONTRIBUTING.md) · [변경 이력](../CHANGELOG.md)
- [실험 원자료](experiments/) · [제출 묶음 재현](submission/README.md)

## 폴더 기준

`docs`는 소개와 기술 문서, 대회 산출물을 찾는 입구입니다. 실행 코드·데이터 경로와 연결된 기존 규격은 옮기지 않았습니다.

```text
docs/
  README.md            문서 목차
  getting-started.md   로컬 실행
  architecture.md      시스템 구조
  evaluation.md        실험 결과와 한계
  artifacts.md         원본·공개 사본 목록
  competition/         대회 공고·안내·수상 기록
  presentation/        최종 발표 PDF와 원본 다운로드
  report/final/        보고서 PDF·HTML 원고·그림
  readme/              대표 시연 GIF와 화면 캡처
  development/         버전별 API·DB·입력 규격
  data/                데이터 검증·형식·출처
  experiments/         실험 입력·결과·재현 코드
  deployment/          배포 절차·설정 안내
  submission/          제출 묶음 생성·검사
  team/                당시 협업·작업 인계 기록
  design/              당시 설계 보완 자료
```

`team`·`design`·버전별 개발 문서는 작성 당시의 기록입니다. 그 안의 ‘예정·미완료’는 당시 상태이며, 현재 공개 프로젝트 소개는 루트 README와 이 목차를 기준으로 읽습니다. 비공개 개발 저장소로 향하는 과거 PR·이슈 링크는 접근 권한이 필요할 수 있습니다.
