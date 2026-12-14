# BF2-5 — systemd Dependency 및 Drop-in 설정 오류

## 1. 개요

| 항목 | 내용 |
|---|---|
| 환경 | Rocky Linux 8.10 |
| 대상 | `rh342-bf25-prepare.service`, `rh342-bf25-app.service` |
| 장애 | 선행 서비스 실패로 인한 의존 서비스 실행 장애 |
| 진단 | systemd unit 의존성과 Drop-in 설정 조사 |

## 2. 문제 현상

`rh342-bf25-app.service`가 정상적으로 실행되지 않았다. 연관된 `rh342-bf25-prepare.service`의 실행 실패를 확인했다.

## 3. 원인 분석

주요 진단 명령:

```bash
systemctl status rh342-bf25-app.service
systemctl status rh342-bf25-prepare.service
systemctl cat rh342-bf25-prepare.service
```

`systemctl cat`으로 기본 unit과 Drop-in 설정을 함께 조사했다.

문제가 발생한 파일:

```text
/etc/systemd/system/rh342-bf25-prepare.service.d/override.conf
```

Drop-in 설정의 `ExecStart`가 `/usr/bin/false`로 지정되어 있었다. 해당 명령은 실패 종료 코드를 반환하므로 선행 서비스의 실행이 실패하고 의존 서비스인 `app`의 시작에도 영향을 주었다.

## 4. 해결 과정

잘못된 Drop-in 설정을 교정하여 `prepare`의 실행 명령이 `/usr/bin/true`가 되도록 복구했다.

| 변경 전 | 복구 후 실제 실행 명령 |
|---|---|
| `ExecStart=/usr/bin/false` | `ExecStart=/usr/bin/true` |

변경한 unit 설정을 반영하고 서비스를 정상화했다. Drop-in이 기본 unit의 설정을 변경할 수 있으므로 기본 unit만 확인해서는 실제 실행 설정을 판단할 수 없다.

## 5. 결과

재부팅 후 확인한 상태:

| 확인 항목 | 결과 |
|---|---|
| `rh342-bf25-prepare.service` | `active (exited)` |
| prepare 실행 결과 | `/usr/bin/true`, `status=0/SUCCESS` |
| `rh342-bf25-app.service` | `active` |
| `systemctl is-system-running` | `running` |
| `systemctl is-active multi-user.target` | `active` |
| `systemctl --failed` | `0 loaded units listed` |

선행 서비스와 의존 서비스를 정상화하고 재부팅 후에도 정상 상태가 유지되는 것을 확인했다.
