# BF2-1 — systemd 서비스 실행 계정 오류

## 1. 개요

| 항목 | 내용 |
|---|---|
| 환경 | Rocky Linux 8.10 |
| 대상 | `rh342-boot-observer.service` |
| 장애 | 서비스 실행 계정 설정 오류 |
| 진단 | Failed unit 및 systemd unit 설정 조사 |

## 2. 문제 현상

시스템 부팅 후 `systemctl --failed`에서 `rh342-boot-observer.service`가 `failed` 상태로 확인되었다.

## 3. 원인 분석

```bash
systemctl --failed
systemctl cat rh342-boot-observer.service
```

Failed unit을 식별한 뒤 실제 unit 설정을 확인했다.

```ini
User=nobdoy
```

서비스 실행 계정이 `nobody`가 아닌 `nobdoy`로 잘못 지정되어 있었다. systemd가 지정된 실행 계정을 사용할 수 없어 서비스 시작에 실패한 것이 원인이었다.

## 4. 해결 과정

`/etc/systemd/system/rh342-boot-observer.service`의 실행 계정을 수정했다.

```ini
User=nobody
```

```bash
systemctl daemon-reload
systemctl restart rh342-boot-observer.service
```

`daemon-reload`로 변경된 unit 설정을 systemd에 반영한 뒤 서비스를 재시작했다.

## 5. 결과

- 재부팅 후 서비스가 `active (running)` 상태로 유지되었다.
- 실제 서비스 프로세스가 `nobody` 계정으로 실행되는 것을 확인했다.
