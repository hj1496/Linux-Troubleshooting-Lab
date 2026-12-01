# BF7-9 — tcpdump로 Router FORWARD 차단 지점 특정

## 1. 개요

| 항목 | 내용 |
|---|---|
| 환경 | Rocky Linux 8.10 / `bf9-client` → `bf9-router` → `bf9-server` |
| 목적지 | `10.120.2.20:8080` |
| 원인 | Router nftables FORWARD 체인의 TCP 8080 DROP |
| 진단 | Router ingress·egress 패킷 캡처 비교 |
```
[node1]

┌───────────────────────────┐
│ bf9-client                │
│ 10.120.1.10               │
└────────────┬──────────────┘
             │
             │ TCP SYN :8080
             ▼
┌───────────────────────────┐
│ bf9-router                │
│                           │
│ bf9-r1 : 10.120.1.1       │
│    │                      │
│    ▼                      │
│ nftables FORWARD          │
│ tcp dport 8080 DROP [X]   │
│    │                      │
│    ▼                      │
│ bf9-r2 : 10.120.2.1       │
└────────────┬──────────────┘
             │
             │ TCP SYN 미도착
             ▼
┌───────────────────────────┐
│ bf9-server                │
│ 10.120.2.20:8080          │
└───────────────────────────┘

[패킷 캡처]
bf9-r1 : SYN 확인
bf9-r2 : SYN 미확인

[원인]
Router FORWARD 체인의 TCP 8080 DROP
```
## 2. 문제 현상

Client의 TCP 8080 연결이 Server에 도달하지 못했다. Client가 보낸 SYN은 Router의 Client 측 인터페이스에서 보이지만 Server 측에서는 보이지 않았다.

## 3. 원인 분석

통신 경로:

```text
bf9-client 10.120.1.10
    → bf9-router: bf9-r1(10.120.1.1), bf9-r2(10.120.2.1)
    → bf9-server 10.120.2.20:8080
```

| 패킷 캡처 지점 | TCP SYN |
|---|---|
| Router ingress `bf9-r1` | 관찰됨 |
| Router egress `bf9-r2` | 관찰되지 않음 |

Router에서 `ip_forward=1`을 확인했다. 이어 nftables에서 다음 규칙을 확인했다.

```text
table inet bf9filter
chain forward
    policy accept
    tcp dport 8080 drop
```

FORWARD 체인의 명시적 DROP이 `policy accept`보다 먼저 패킷에 적용된다.

**원인:** Router의 FORWARD 단계에서 TCP 8080 패킷이 폐기됨.

## 4. 해결 과정

Router의 FORWARD 체인에서 TCP 8080 포트를 차단하는 DROP 규칙의 handle을 조회하였다.

```bash
ip netns exec bf9-router nft -a list chain inet bf9filter forward
```

확인한 handle을 이용하여 해당 DROP 규칙만 삭제하는 방식으로 조치하였다.

```bash
ip netns exec bf9-router nft delete rule inet bf9filter forward handle <HANDLE>
```

전체 방화벽 규칙을 초기화하지 않고 장애를 유발한 규칙만 제거하여 기존 방화벽 정책에 미치는 영향을 최소화하였다.

## 5. 결과

- Router의 ingress·egress 패킷을 비교하여 패킷 차단 지점을 특정하였다.
    
- FORWARD 체인의 TCP 8080 DROP 규칙을 장애 원인으로 식별하고 해당 규칙을 제거하였다.
