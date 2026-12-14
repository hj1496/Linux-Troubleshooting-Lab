# BF2-2 — fstab UUID 오류로 인한 Emergency Mode

## 1. 개요

| 항목 | 내용 |
|---|---|
| 환경 | Rocky Linux 8.10 |
| 대상 | `/boot`, `/dev/sda1`, `/etc/fstab` |
| 장애 | 잘못된 UUID로 인한 필수 파일시스템 마운트 실패 |
| 진단 | 실제 블록 장치와 영구 마운트 설정 비교 |

## 2. 문제 현상

시스템 부팅 중 Emergency Mode에 진입했다. Failed unit을 조사하고 `/boot`의 마운트 상태를 확인한 결과, `/boot`가 마운트되지 않은 상태였다.

## 3. 원인 분석

주요 진단 명령:

```bash
systemctl --failed
findmnt /boot
blkid /dev/sda1
cat /etc/fstab
```

- `findmnt /boot`: 실제 마운트 상태 확인.
- `blkid`: 블록 장치의 파일시스템 UUID 확인.
- `/etc/fstab`: 부팅 시 사용할 마운트 설정 확인.

`/etc/fstab`의 `/boot` UUID와 실제 `/dev/sda1`의 UUID가 일치하지 않았다. systemd가 fstab에서 생성한 마운트 unit이 지정된 장치를 찾지 못해 정상 부팅이 중단된 것이 원인이었다.

## 4. 해결 과정

`/etc/fstab`의 `/boot` 항목을 실제 `/dev/sda1`의 UUID로 수정했다.

복구 확인에 사용하는 명령:

```bash
systemctl daemon-reload
mount -a
findmnt /boot
```

`mount -a`로 fstab 설정을 적용하고 `findmnt`로 실제 마운트 여부를 확인할 수 있다.

## 5. 결과

- `/boot`의 실제 UUID와 fstab 설정 간 불일치를 해소했다.
- 잘못된 마운트 설정을 수정하여 시스템을 정상화했다.
