# BF2-3 — GRUB 커널 부팅 파라미터 오류

## 1. 개요

| 항목 | 내용 |
|---|---|
| 환경 | Rocky Linux 8.10 / LVM root filesystem |
| 대상 | GRUB, BLS 부팅 설정, `root=` 파라미터 |
| 장애 | 존재하지 않는 루트 장치 지정으로 인한 부팅 실패 |
| 진단 | 실제 루트 장치와 커널 부팅 파라미터 비교 |

## 2. 문제 현상

정상적인 루트 파일시스템을 찾지 못해 시스템 부팅에 실패했다.

커널에 전달된 잘못된 루트 장치 설정은 다음과 같다.

```text
root=/dev/mapper/rl-bf23missing
```

## 3. 원인 분석

실제 루트 논리 볼륨은 `/dev/mapper/rl-root`이다. `root=` 파라미터가 존재하지 않는 장치를 가리키고 있어 initramfs 단계에서 루트 파일시스템을 준비하지 못했다.

관련 설정과 상태를 조사하는 주요 명령:

```bash
cat /proc/cmdline
lsblk
grubby --info=ALL
ls /boot/loader/entries/
```

`/proc/cmdline`은 실행 중인 커널에 전달된 파라미터이며, `/boot/loader/entries/`는 BLS 방식의 커널별 부팅 설정을 보관한다.

## 4. 해결 과정

다음 BLS 설정 파일을 직접 수정했다.

```text
/boot/loader/entries/9452176c8f6e418299a4d02873e78337-4.18.0-553.134.1.el8_10.x86_64.conf
```

`options`에 포함된 잘못된 루트 장치 값을 정상값으로 변경하고, 불필요하게 추가된 파라미터를 제거했다.

| 변경 전 | 변경 후 |
|---|---|
| `root=/dev/mapper/rl-bf23missing` | `root=/dev/mapper/rl-root` |

GRUB 메뉴에서의 일회성 편집과 달리 BLS 설정 파일을 수정하면 해당 부팅 항목의 설정을 영구적으로 변경할 수 있다.

## 5. 결과

재부팅 후 SSH로 다시 접속하여 다음 항목을 확인했다.

```bash
cat /proc/cmdline
systemctl --failed
systemctl is-system-running
```

- 커널 부팅 파라미터 정상화.
- Failed unit: 0개.
- 시스템 상태: `running`.
- 재부팅 후에도 수정된 부팅 설정 유지.
