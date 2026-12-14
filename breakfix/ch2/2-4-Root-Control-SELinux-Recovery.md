# BF2-4 — Root 제어권 복구 및 SELinux 인증 장애

## 1. 개요

| 항목 | 내용 |
|---|---|
| 환경 | Rocky Linux 8.10 / SELinux Enforcing |
| 대상 | Root 계정, initramfs, `/etc/shadow` |
| 장애 | Root 접근 불가 및 SELinux 인증 파일 Context 오류 |
| 진단 | 부팅 환경, AVC 로그, 파일 보안 Context 조사 |

## 2. 문제 현상

Root 계정에 접근할 수 없어 부팅 단계에서 제어권을 복구했다. 인증 장애를 추가로 조사하는 과정에서 `/etc/shadow`에 대한 SELinux 접근 거부를 확인했다.

## 3. 원인 분석

`rd.break`로 initramfs 환경에 진입하여 `findmnt /sysroot`로 실제 루트 파일시스템을 확인했다. `/dev/mapper/rl-root`는 XFS이며 읽기 전용(`ro`)으로 마운트되어 있었다.

인증 관련 AVC 로그와 파일 Context를 조사하는 주요 명령:

```bash
ausearch -m AVC -ts recent
ls -Z /etc/shadow
getenforce
```

AVC에서 확인한 핵심 정보:

| 항목 | 내용 |
|---|---|
| 접근 프로세스 | `unix_chkpwd` |
| 대상 파일 | `shadow` |
| Source type | `chkpwd_t` |
| Target type | `unlabeled_t` |
| 결과 | 접근 거부 (`EACCES`) |

`/etc/shadow`의 잘못된 SELinux Context로 인해 인증 프로세스가 파일을 읽지 못한 것이 인증 장애의 원인이었다.

## 4. 해결 과정

GRUB에서 커널 부팅 파라미터에 `rd.break`를 추가하고 부팅했다.

```bash
mount -o remount,rw /sysroot
chroot /sysroot
passwd root
touch /.autorelabel
exit
exit
```

- `remount,rw`: 실제 루트 파일시스템을 쓰기 가능 상태로 변경.
- `chroot`: 설치된 시스템을 루트로 사용하는 환경으로 전환.
- `passwd root`: Root 비밀번호 재설정.
- `/.autorelabel`: 부팅 과정에서 SELinux 파일 Context 재설정 요청.

SELinux를 비활성화하는 대신 파일 Context를 정상화하는 방식으로 복구했다.

## 5. 결과

- Root 콘솔 로그인 및 SSH 접속 정상화.
- `/etc/shadow`의 Context: `system_u:object_r:shadow_t:s0`.
- `getenforce`: `Enforcing`.
- Root 제어권을 복구하면서 SELinux 보안 정책을 유지했다.
