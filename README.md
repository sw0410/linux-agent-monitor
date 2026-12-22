# linux-agent-monitor

리눅스 서버에 앱 실행 환경을 구성하고, Bash 스크립트로 앱과 시스템 상태를 매분 기록하는 실습 프로젝트입니다.

## 다루는 것

- SSH 포트 변경(20022)과 root 원격 로그인 차단
- 방화벽(UFW): 20022/tcp, 15034/tcp만 허용
- 역할별 계정·그룹과 디렉터리 권한
- `monitor.sh`: 프로세스·포트 점검, CPU·메모리·디스크 수집, 로그 기록
- cron 매분 실행과 로그 용량 관리(10MB / 10개)

## 구성

| 경로 | 내용 | 상태 |
|---|---|---|
| `docs/report.md` | 요구사항 수행 내역서 | 작성 중 |
| `scripts/monitor.sh` | 상태 수집·기록 스크립트 | 예정 |
| `scripts/report.sh` | 로그 요약 리포트(보너스) | 예정 |

## 실습 환경

Ubuntu 22.04 (Docker 컨테이너), Intel CPU
