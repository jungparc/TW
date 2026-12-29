---
layout:
  width: default
  title:
    visible: true
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: false
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
tags:
  - network-firewall
  - log-crash-search
---

# Network Firewall 생성, 정책 구성 및 로그 전송 설정하기

## 시작하기 전에

Network Firewall은 NHN Cloud에서 사용하는 인프라 자산을 안전하게 보호하기 위해 제공하는 관리형 네트워크 보안 서비스입니다. 별도의 방화벽 제품 없이도 내·외부 통신 경로에 위치한 방화벽을 간편하게 운영할 수 있으며, VPC 간 트래픽과 인바운드·아웃바운드 트래픽을 통합적으로 제어하고 실시간 로그를 기록할 수 있습니다.

이 가이드에서는 Network Firewall을 생성하고 서브넷 간 트래픽이 Network Firewall을 경유하도록 라우팅을 설정한 뒤 허용 정책을 구성하는 방법을 살펴봅니다. **정책**은 Network Firewall에서 트래픽을 제어하는 단위로, 출발지/목적지 인터페이스, 출발지, 목적지, 목적지 포트, 동작(허용 또는 차단)으로 구성된 ACL입니다. 정책 구성을 마치면 허용되거나 차단된 트래픽 로그를 외부로 전송하는 방법도 함께 다루며, 여기에서는 NHN Cloud의 Log & Crash Search로 전송하는 시나리오를 예시로 다룹니다.

<img src="../.gitbook/assets/network-firewall-policy-configuration-architecture.svg" alt="사용자의 접속이 Internet Gateway와 Network Firewall을 거쳐 웹 인스턴스에 도달하고, 웹 인스턴스에서 DB 인스턴스로 가는 트래픽은 Network Firewall의 ACL 정책에 따라 MySQL만 허용되며, 로그는 Log & Crash Search로 전송되는 구성" width="100%">

{% hint style="info" %}
**Security Groups, Network ACL과의 역할 분담**
Network Firewall, Security Groups, Network ACL은 모두 트래픽을 제어하지만, 적용 범위와 방식이 다릅니다. 각 서비스는 독립적으로 동작하므로 모두에서 허용해야 트래픽이 통과합니다. Network ACL은 Security Groups보다 먼저 적용됩니다.

| 구분 | Security Groups | Network ACL | Network Firewall |
|---|---|---|---|
| 적용 단위 | 인스턴스 | 네트워크(서브넷), 인스턴스 | VPC(서브넷) |
| 동작 | 허용만 설정 | 허용, 차단 모두 설정 | 허용, 차단 모두 설정 |
| 기본 정책 | 모든 아웃바운드 허용, 모든 인바운드 차단 | 화이트리스트/블랙리스트 선택 지원 | 모든 트래픽 차단(default-deny) |
| 로그 | [Flow Log](https://www.nhncloud.com/kr/service/network/flow-log)로 수집 가능 | 미지원 | 정책별 로깅 가능 |
| 우선순위 | 없음(규칙 합집합 적용) | order 번호로 순서 지정 | 우선순위 번호로 순서 지정 |
{% endhint %}

## 사전 준비하기

이 가이드는 하나의 VPC 안에서 웹 서브넷과 DB 서브넷 사이의 트래픽을 Network Firewall로 제어하는 구성을 예시로 설명합니다.

| 구분 | CIDR | 용도 |
|---|---|---|
| VPC | 192.168.0.0/16 | Network Firewall과 웹·DB 서브넷이 속한 VPC |
| 트래픽 서브넷 | 192.168.0.0/28 | Network Firewall 생성 시 **서브넷**에 지정 |
| NAT 서브넷 | 192.168.0.16/28 | Network Firewall 생성 시 **NAT**에 지정 |
| 외부 전송 서브넷 | 192.168.0.32/28 | Network Firewall 생성 시 **외부 전송**에 지정 |
| 웹 서브넷 | 192.168.20.0/24 | 보호 대상(출발지) |
| DB 서브넷 | 192.168.10.0/24 | 보호 대상(목적지) |

- 위 표의 VPC와 서브넷이 생성되어 있고, VPC의 기본 라우팅 테이블에 인터넷 게이트웨이가 연결되어 있어야 합니다. 준비할 항목은 [단일 VPC 내 여러 개의 서브넷 구성 시 준비 사항](https://docs.nhncloud.com/ko/Security/Network-Firewall/ko/console-user-guide/network-firewall-start/#preparations-for-configuring-multiple-subnets-within-a-single-vpc)을 참고하세요.
- Network Firewall 서비스가 활성화되어 있어야 합니다. 서비스는 **프로젝트 서비스** 화면의 Security 분류에서 **Network Firewall**을 선택해 활성화합니다.
- 웹 서브넷과 DB 서브넷에 인스턴스가 하나씩 생성되어 있어야 합니다. 이 가이드에서는 웹 서브넷의 인스턴스에서 DB 서브넷의 인스턴스로 MySQL 접속을 시도해 정책이 적용되는지 확인하므로, DB 서브넷의 인스턴스에서 MySQL이 3306 포트로 실행 중이어야 합니다. 인스턴스 생성 방법은 [인스턴스 생성](https://docs.nhncloud.com/ko/Compute/Instance/ko/console-guide/#create-instances)을 참고하세요.
- 트래픽 로그 외부 전송을 위한 Log & Crash Search 서비스가 활성화되어 있어야 합니다. Network Firewall의 트래픽 로그 외부 전송은 Syslog, Object Storage, Log & Crash Search를 지원하며, 이 가이드에서는 Log & Crash Search로 전송하는 경우를 예시로 설명합니다.

## Network Firewall 생성하기

사전 준비에서 만든 VPC와 트래픽·NAT·외부 전송 서브넷을 지정해 Network Firewall을 생성합니다.

1. NHN Cloud 콘솔에서 **Security > Network Firewall**을 클릭하세요.

2. 다음 정보를 입력합니다.

    - **RBAC**: <strong>네, 부여합니다.</strong>를 선택합니다. Network Firewall의 API 연동에 필요한 필수 권한입니다.
    - **구성 방식**: **단일**을 선택합니다.
    - **Active**, **Standby**: 가용성 영역을 선택합니다. 단일 구성에서도 두 항목을 모두 지정해야 하며, 같은 가용성 영역을 선택할 수 있습니다.
    - **VPC**: 사전 준비에서 만든 VPC(`192.168.0.0/16`)를 선택합니다.
    - **서브넷**: 트래픽 서브넷(`192.168.0.0/28`)을 선택합니다.
    - **NAT**: NAT 서브넷(`192.168.0.16/28`)을 선택합니다.
    - **외부 전송**: 외부 전송 서브넷(`192.168.0.32/28`)을 선택합니다.

    각 항목에 대한 자세한 설명은 [Network Firewall 생성하기](https://docs.nhncloud.com/ko/Security/Network-Firewall/ko/console-user-guide/network-firewall-start/#create-network-firewall)를 참고하세요.

3. **Network Firewall 생성**을 클릭한 뒤, **Network Firewall 생성 정보** 창에서 내용을 확인하고 **Network Firewall 생성**을 클릭하세요.

생성에는 몇 분 정도 걸릴 수 있습니다. 생성이 완료되면 **정책 > ACL** 탭에 모든 트래픽을 차단하는 `default-deny` 정책이 표시됩니다.

{% hint style="info" %}
Network Firewall은 생성 시점부터 과금이 시작됩니다. 이중화(HA) 구성이 아닌 단일 구성을 선택하면 1대만 과금됩니다.
{% endhint %}

## Network Firewall 경유 라우팅 설정하기

서브넷은 생성 시 VPC의 기본 라우팅 테이블에 연결됩니다. 이 상태에서는 웹 서브넷과 DB 서브넷 사이의 트래픽이 Network Firewall을 거치지 않으므로, 두 서브넷에 연결할 라우팅 테이블을 따로 만들고 Network Firewall로 향하는 라우트를 추가합니다.

1. NHN Cloud 콘솔에서 **Network > Routing**을 클릭하세요.

2. **+ 라우팅 테이블 생성**을 클릭한 뒤 다음 정보를 입력합니다.

    - **이름**: `nf-spoke-rt`를 입력합니다.
    - **VPC**: 사전 준비에서 만든 VPC(`192.168.0.0/16`)를 선택합니다.
    - **라우팅 방식**: <strong>분산형 라우팅(DVR)</strong>을 선택합니다.

3. **확인**을 클릭하세요.

4. 목록에서 `nf-spoke-rt`를 선택하고 **라우트** 탭에서 **+ 라우트 생성**을 클릭해 다음 라우트 3개를 추가합니다. **게이트웨이**는 모두 `VIRTUAL_IP: NetworkFirewall_INF_TRAFFIC_VIP`를 선택합니다.

    | 대상 CIDR | 용도 |
    |---|---|
    | 0.0.0.0/0 | 외부와 주고받는 트래픽 |
    | 192.168.20.0/24 | 웹 서브넷으로 가는 트래픽 |
    | 192.168.10.0/24 | DB 서브넷으로 가는 트래픽 |

5. **Network > Subnet**에서 웹 서브넷을 선택하고 **라우팅 테이블 연결**을 클릭한 뒤, `nf-spoke-rt`를 선택하고 **확인**을 클릭하세요. DB 서브넷도 같은 방식으로 연결합니다.

{% hint style="info" %}
서브넷의 인스턴스에 플로팅 IP가 연결되어 있으면 라우팅 테이블을 연결할 수 없습니다. 이 경우 **Network > Floating IP**에서 플로팅 IP 연결을 해제한 뒤 다시 시도하세요. 플로팅 IP를 해제한 인스턴스에 접속하는 방법은 [동작 확인하기](#동작-확인하기)에서 설명합니다.
{% endhint %}

## 허용 정책 추가하기

Network Firewall은 기본 정책이 모든 트래픽 차단(`default-deny`)입니다. 따라서 필요한 트래픽만 명시적으로 허용하는 방식으로 정책을 구성합니다.

다음 예시는 웹 서브넷(`192.168.20.0/24`)에서 DB 서브넷(`192.168.10.0/24`)으로의 MySQL(TCP/3306) 접근을 허용하는 정책을 추가합니다.

{% stepper %}

{% step %}
### IP 객체 등록

정책에서 사용할 출발지, 목적지를 IP 객체로 먼저 등록합니다. 객체를 만들어 두면 여러 정책에서 재사용할 수 있고, IP 대역이 변경되더라도 객체만 수정하면 됩니다.

1. NHN Cloud 콘솔에서 **Security > Network Firewall**을 클릭하세요.

2. **객체 > IP** 탭을 클릭하세요.

3. **+ 추가**를 클릭한 뒤 다음 정보를 입력해 웹 서브넷 객체를 등록합니다.

    - **이름**: 객체를 식별할 수 있도록 `web-subnet`을 입력합니다.
    - **타입**: 서브넷, 범위, 그룹 중 **서브넷**을 선택합니다.
    - **IP 주소**: `192.168.20.0/24`를 CIDR 형식으로 입력합니다.

4. **확인**을 클릭하세요.

5. 같은 방식으로 DB 서브넷 객체도 등록합니다.

    - **이름**: `db-subnet`
    - **타입**: **서브넷**
    - **IP 주소**: `192.168.10.0/24`
{% endstep %}

{% step %}
### 포트 객체 등록

정책에서 목적지 포트로 사용할 포트 객체를 등록합니다.

1. **객체 > 포트** 탭을 클릭하세요.

2. **+ 추가**를 클릭한 뒤 다음 정보를 입력합니다.

    - **이름**: 객체를 식별할 수 있도록 `mysql-port`를 입력합니다.
    - **타입**: **포트**를 선택합니다.
    - **프로토콜**: TCP, UDP, ICMP 중 **TCP**를 선택합니다.
    - **포트 번호**: MySQL의 기본 포트인 `3306`을 입력합니다.

3. **확인**을 클릭하세요.
{% endstep %}

{% step %}
### 정책 추가

등록한 객체를 출발지, 목적지, 목적지 포트로 지정해 허용 정책을 추가합니다.

1. **정책 > ACL** 탭을 클릭하세요.

2. **+ 추가**를 클릭한 뒤 **정책 추가** 창에서 다음 정보를 입력합니다.

    - **이름**: 정책의 의도를 알 수 있도록 `allow-web-to-db-mysql`을 입력합니다.
    - **설명**: 선택 사항입니다. `웹 서브넷에서 DB 서브넷으로의 MySQL 접근 허용`처럼 정책의 용도를 입력합니다.
    - **상태**: **활성화**를 선택합니다. 비활성화하면 정책이 적용되지 않습니다.
    - **동작**: 허용과 차단 중 **허용**을 선택합니다.
    - **스케줄**: **항상**을 선택합니다. 특정 시간대에만 적용하려면 스케줄을 지정합니다.
    - **로깅**: **사용**을 선택합니다. 이 정책에 해당하는 트래픽의 로그를 기록합니다.

3. **출발지 인터페이스** 영역에서 **+** 버튼을 클릭하면 등록된 인터페이스 목록이 나타납니다. `TRAFFIC` 인터페이스를 선택한 뒤 **확인**을 클릭하세요.

4. **목적지 인터페이스** 영역에서 **+** 버튼을 클릭한 뒤, 마찬가지로 `TRAFFIC` 인터페이스를 선택하고 **확인**을 클릭하세요.

{% hint style="info" %}
인터페이스는 Network Firewall 생성 시 지정한 서브넷에 자동으로 생성됩니다. **인터페이스** 탭에서 등록된 인터페이스 목록을 확인할 수 있습니다. 같은 VPC 내 서브넷 간 트래픽을 제어하려면 출발지·목적지 인터페이스 모두 `TRAFFIC`을 선택합니다.
{% endhint %}

5. **출발지** 영역에서 **+** 버튼을 클릭하면 등록된 IP 객체 목록이 나타납니다. `web-subnet` 객체를 선택한 뒤 **확인**을 클릭하세요.

6. **목적지** 영역에서 **+** 버튼을 클릭한 뒤, `db-subnet` 객체를 선택하고 **확인**을 클릭하세요.

7. **목적지 포트** 영역에서 **+** 버튼을 클릭한 뒤, `mysql-port` 객체를 선택하고 **확인**을 클릭하세요.

8. **적용**을 클릭하세요.

정책이 추가되면 ACL 목록에 새 행이 나타납니다. 새 정책은 `default-deny` 위에 자동 배정되어 더 높은 우선순위를 갖습니다. 정책은 우선순위가 높은 순서(숫자가 작은 순서)대로 평가되므로, 조건에 맞는 트래픽은 `default-deny`에 도달하기 전에 이 정책으로 허용됩니다.

{% hint style="info" %}
`default-deny`는 항상 맨 아래에 위치하며, 그 아래로는 정책을 이동할 수 없습니다. 정책 간 순서를 조정하려면 **이동**을 클릭하세요.
{% endhint %}

{% endstep %}

{% endstepper %}

## 로그 확인 및 Log & Crash Search 연동하기

### 콘솔에서 로그 확인하기

정책에 로깅을 활성화했다면, **로그** 탭에서 트래픽 로그를 조회할 수 있습니다.

1. NHN Cloud 콘솔에서 **Security > Network Firewall**을 클릭하세요.

2. **로그 > 트래픽** 탭을 클릭하세요.

3. 조회 기간을 설정합니다. 기본값은 **최근 15분**입니다.

4. 특정 트래픽만 조회하려면 조회 기간 오른쪽의 검색 조건을 입력합니다.

    - **출발지**: 출발지 IP 주소를 입력합니다.
    - **목적지**: 목적지 IP 주소를 입력합니다.
    - **목적지 포트**: 목적지 포트 번호를 입력합니다.
    - **프로토콜**: ALL, TCP, UDP 등에서 선택합니다.
    - **동작**: ALL, 허용, 차단 중 선택합니다.

5. **검색**을 클릭하세요. 검색 결과 목록에서 날짜/시간, 출발지, 목적지, 프로토콜, 출발지 포트, 목적지 포트, 동작, 정책 이름, NAT 등을 확인할 수 있습니다.

{% hint style="info" %}
- 아직 Network Firewall을 거친 트래픽이 없으면 검색 결과가 표시되지 않습니다. 이 가이드에서는 [동작 확인하기](#동작-확인하기)에서 트래픽을 보낸 뒤 로그를 확인합니다.
- **엑셀 내려받기**를 클릭해 조회 결과를 다운로드할 수 있습니다.
{% endhint %}

### 기본 차단 정책 로그 활성화하기

기본 정책인 `default-deny`는 별도로 로깅을 활성화해야 로그가 기록됩니다.

1. NHN Cloud 콘솔에서 **Security > Network Firewall**을 클릭하세요.

2. **옵션** 탭을 클릭하세요.

3. **로그 설정** 영역에서 **기본 차단 정책 로그 설정**의 **설정 변경**을 클릭하세요.

4. **로그 설정**을 **사용**으로 변경한 뒤 **저장**을 클릭하세요.

이 설정을 활성화하면 어떤 정책에도 해당하지 않아 기본 차단된 트래픽도 로그에 기록됩니다. 차단된 트래픽의 출발지와 목적지를 파악할 수 있어 정책 누락을 발견하는 데 유용합니다.

### Log & Crash Search로 로그 전송하기

Network Firewall 콘솔의 **로그** 탭은 단기 조회에 적합합니다. 장기 보관이나 검색·알림이 필요하다면 Log & Crash Search로 로그를 전송하세요.

1. NHN Cloud 콘솔에서 **Security > Network Firewall**을 클릭하세요.

2. **옵션** 탭을 클릭한 뒤 **로그 설정** 영역에서 **로그 원격 전송 설정**의 **설정 변경**을 클릭하세요.

3. 전송 대상 중 **Log & Crash Search**를 클릭하세요.

4. **원격 전송**을 **사용**으로 변경하세요.

5. **AppKey** 입력 필드에 Log & Crash Search의 앱키를 입력한 뒤 **검증**을 클릭하세요. 앱키는 **Data & Analytics > Log & Crash Search**를 클릭한 뒤, 왼쪽 메뉴 상단의 서비스 이름 아래에 있는 **URL & Appkey**에서 확인할 수 있습니다.

6. 검증이 완료되면 **저장**을 클릭하세요.

{% hint style="info" %}
**로그 원격 전송 설정**에서 **Syslog** 또는 **Object Storage**를 선택해 Syslog 서버나 Object Storage로도 로그를 전송할 수 있습니다. Syslog를 선택하면 원격지의 IP 주소, 프로토콜(UDP/TCP), 포트 번호를 지정합니다.
{% endhint %}

## 동작 확인하기

웹 서브넷의 인스턴스에 접속해 정책이 의도한 대로 동작하는지 확인합니다.

### 웹 인스턴스 접속 경로 설정하기

웹 서브넷과 DB 서브넷의 트래픽은 모두 Network Firewall을 경유하므로 인스턴스에 플로팅 IP를 직접 연결할 수 없습니다. 대신 플로팅 IP로 들어온 접속을 Network Firewall이 웹 서브넷의 인스턴스로 전달하도록 목적지 NAT를 설정하고, 이 접속을 허용하는 정책을 추가합니다.

1. NHN Cloud 콘솔에서 **Network > Floating IP**를 클릭한 뒤 **플로팅 IP 생성**을 클릭해 플로팅 IP를 만드세요. 이 플로팅 IP는 인스턴스에 연결하지 않고 Network Firewall의 목적지 NAT에 지정해, 외부에서 웹 서브넷의 인스턴스에 접속하는 주소로 사용합니다.

2. **Security > Network Firewall**을 클릭하세요.

3. **객체 > IP** 탭과 **객체 > 포트** 탭에서 다음 객체를 등록합니다.

    | 객체 | 이름 | 타입 | 값 |
    |---|---|---|---|
    | IP | `web-instance` | 서브넷 | 웹 서브넷 인스턴스의 사설 IP 주소. 예: `192.168.20.33/32` |
    | IP | `admin-pc` | 서브넷 | 접속에 사용할 PC의 공인 IP 주소. 예: `203.0.113.10/32` |
    | 포트 | `ssh-port` | 포트 | TCP `22` |

    타입이 **서브넷**인 객체는 CIDR 형식으로 입력하므로, IP 주소 하나만 지정하려면 주소 뒤에 `/32`를 붙입니다.

4. **NAT** 탭의 **목적지**에서 **추가**를 클릭한 뒤 다음 정보를 입력합니다.

    - **이름**: `web-instance-dnat`를 입력합니다.
    - **NAT 전 IP**: 앞에서 준비한 플로팅 IP를 선택합니다.
    - **NAT 후 IP**: `web-instance`를 선택합니다.

5. **추가**를 클릭하세요.

6. **정책 > ACL** 탭에서 **추가**를 클릭한 뒤 다음 정보를 입력합니다.

    - **이름**: `allow-ssh-to-web`을 입력합니다.
    - **동작**: **허용**을 선택합니다.
    - **출발지 인터페이스**: `NAT`를 선택합니다.
    - **목적지 인터페이스**: `TRAFFIC`을 선택합니다.
    - **출발지**: `admin-pc`를 선택합니다.
    - **목적지**: `web-instance`를 선택합니다.
    - **목적지 포트**: `ssh-port`를 선택합니다.

7. **적용**을 클릭하세요.

### 정책 동작 확인하기

1. 접속에 사용할 PC에서 웹 서브넷의 인스턴스에 SSH로 접속합니다.

    ```sh
    ssh -i {key_file} {user}@{floating_ip}
    ```

    `{key_file}`에는 인스턴스에 지정한 키페어의 개인 키 파일 경로를, `{user}`에는 인스턴스 이미지의 기본 계정(예: Ubuntu 이미지는 `ubuntu`)을, `{floating_ip}`에는 **NAT 전 IP**로 지정한 플로팅 IP를 입력합니다.

{% hint style="info" %}
접속되지 않으면 인스턴스의 보안 그룹이 SSH(TCP 22) 접속을 허용하는지 확인하세요.
{% endhint %}

2. 웹 서브넷의 인스턴스에서 DB 서브넷의 MySQL 포트로 접속을 시도합니다.

    ```sh
    mysql -h {db_instance_ip} -P 3306 -u {mysql_user} -p
    ```

    `{db_instance_ip}`에는 DB 서브넷에 있는 인스턴스의 사설 IP 주소를, `{mysql_user}`에는 MySQL 계정 이름을 입력합니다.

3. 접속에 성공하면 **로그 > 트래픽** 탭에서 **초기화**를 클릭한 뒤 **검색**을 클릭해, 해당 트래픽이 `allow-web-to-db-mysql` 정책의 허용 동작으로 기록되었는지 확인하세요. 접속은 되는데 로그가 없다면 트래픽이 Network Firewall을 거치지 않는 것이므로 라우트 설정을 다시 확인하세요.

{% hint style="info" %}
기본 차단 정책 로그를 사용하면 `default-deny` 로그가 함께 표시되어 허용 로그를 찾기 어려울 수 있습니다. 이 경우 **목적지 포트**에 `3306`을 입력한 뒤 **검색**을 클릭해 결과를 좁히세요.
{% endhint %}

4. 허용 정책에 해당하지 않는 트래픽이 차단되는지 확인합니다. MySQL 접속을 종료한 뒤 웹 서브넷의 인스턴스에서 DB 서브넷의 인스턴스로 SSH 접속을 시도하세요.

    ```sh
    ssh -o ConnectTimeout=10 {user}@{db_instance_ip}
    ```

    응답 없이 시간 초과로 끝나면 `default-deny` 정책으로 차단된 것입니다. 기본 차단 정책 로그를 활성화했다면 **로그 > 트래픽** 탭에서 정책 이름이 `default-deny`인 로그도 확인할 수 있습니다.

## 응용하기

<table data-view="cards">
  <thead>
    <tr>
      <th></th>
      <th></th>
      <th></th>
      <th data-hidden data-card-target data-type="content-ref"></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><h4><i class="fa-table-list">:table-list:</i></h4></td>
      <td><strong>정책 일괄 등록</strong></td>
      <td>템플릿을 다운로드해 작성한 뒤 업로드하면 여러 정책을 한 번에 추가할 수 있습니다.</td>
      <td><a href="https://docs.nhncloud.com/ko/Security/Network-Firewall/ko/console-user-guide/policy/#batch-register-policies">https://docs.nhncloud.com/ko/Security/Network-Firewall/ko/console-user-guide/policy/#batch-register-policies</a></td>
    </tr>
    <tr>
      <td><h4><i class="fa-server">:server:</i></h4></td>
      <td><strong>인스턴스 객체 활용</strong></td>
      <td>프로젝트 내 인스턴스의 IP를 자동으로 가져와 객체로 등록할 수 있습니다.</td>
      <td><a href="https://docs.nhncloud.com/ko/Security/Network-Firewall/ko/console-user-guide/object/#additional-features">https://docs.nhncloud.com/ko/Security/Network-Firewall/ko/console-user-guide/object/#additional-features</a></td>
    </tr>
    <tr>
      <td><h4><i class="fa-network-wired">:network-wired:</i></h4></td>
      <td><strong>인터페이스 분리</strong></td>
      <td>용도별 인터페이스를 추가 등록하면 더 세분화된 정책을 구성할 수 있습니다.</td>
      <td><a href="https://docs.nhncloud.com/ko/Security/Network-Firewall/ko/console-user-guide/interface/">https://docs.nhncloud.com/ko/Security/Network-Firewall/ko/console-user-guide/interface/</a></td>
    </tr>
  </tbody>
</table>

## 리소스 정리하기

실습 목적으로 따라한 경우, 더 이상 사용하지 않는 리소스를 삭제해 불필요한 과금을 방지합니다.

1. NHN Cloud 콘솔에서 **Network > Subnet**을 클릭한 뒤 웹 서브넷을 선택하고 **라우팅 테이블 연결 해제**를 클릭하세요. DB 서브넷도 같은 방식으로 해제합니다.

2. **Network > Routing**에서 `nf-spoke-rt`를 선택하고 **삭제**를 클릭하세요.

3. **Security > Network Firewall**의 **옵션** 탭에서 **Network Firewall 삭제**를 클릭하세요. 삭제에는 1분 이상 걸릴 수 있습니다.

{% hint style="warning" %}
Network Firewall을 삭제하면 등록된 정책, 객체, NAT 설정이 함께 삭제되며 복구할 수 없습니다.
{% endhint %}

4. **Network > Floating IP**에서 목적지 NAT에 지정했던 플로팅 IP를 선택하고 **플로팅 IP 삭제**를 클릭하세요.

5. 웹 서브넷과 DB 서브넷의 인스턴스가 더 이상 필요하지 않으면 **Compute > Instance**에서 삭제하세요. 인스턴스를 선택한 다음 목록 상단의 더보기(⋯) 아이콘을 클릭하고 **인스턴스 삭제**를 클릭한 뒤, **인스턴스 삭제** 창에 표시된 문구를 입력해 삭제합니다.

{% hint style="info" %}
블록 스토리지의 삭제 정책이 **인스턴스 삭제 시 유지**이면 인스턴스를 삭제해도 블록 스토리지가 남아 과금됩니다. 이 경우 **Storage > Block Storage**에서 블록 스토리지도 삭제하세요.
{% endhint %}

6. 이 가이드를 위해 VPC와 서브넷, 인터넷 게이트웨이를 새로 만들었다면 **Network** 메뉴에서 서브넷, 인터넷 게이트웨이, VPC 순서로 삭제하세요.

## 용어 알아보기

<table data-full-width="false"><thead><tr><th width="168">용어</th><th width="600">설명</th></tr></thead><tbody><tr><td>Network Firewall</td><td>NHN Cloud에서 사용하는 인프라 자산을 안전하게 보호하기 위해 사용하는 네트워크 방화벽 서비스</td></tr><tr><td>방화벽</td><td>미리 정의된 보안 규칙에 기반하여 들어오고 나가는 네트워크 트래픽을 모니터링하고 제어하는 네트워크 보안 시스템</td></tr><tr><td>트래픽</td><td>일정 시간 동안 네트워크를 통해 송수신되는 데이터의 양</td></tr><tr><td>ACL</td><td>접근 제어 목록. 네트워크의 유입/유출 트래픽을 제어하는 기능</td></tr><tr><td>허용 정책</td><td>조건에 맞는 트래픽을 통과시키는 정책. 모든 트래픽이 차단된 상태에서 필요한 통신만 여는 데 사용함</td></tr><tr><td>보안 그룹</td><td>인스턴스의 송수신 트래픽을 제어하는 기능</td></tr><tr><td>VPC</td><td>가상 사설 클라우드. 논리적으로 분리된 가상의 네트워크</td></tr><tr><td>서브넷</td><td>Subnetwork를 의미하며, IP 네트워크를 더 작은 단위로 세분화한 IP 주소 영역</td></tr><tr><td>CIDR</td><td>클래스 없는 도메인 간 라우팅 기법이자, IP 주소를 효율적으로 사용하기 위한 IP 주소 할당 방법. '사이더' 또는 'CIDR[씨아이디알]'로 읽음</td></tr><tr><td>목적지 NAT</td><td>외부에서 플로팅 IP로 들어온 트래픽의 목적지를 내부 인스턴스의 사설 IP 주소로 바꿔 전달하는 설정</td></tr></tbody></table>

***

{% hint style="info" %}
이 문서는 작성 시점을 기준으로 한 참고용 정보입니다. 실제 서비스 화면·기능 및 공식 [NHN Cloud 사용자 가이드](https://docs.nhncloud.com/ko/nhncloud/ko/overview/)의 내용과 다를 수 있으므로, 최신 정보는 공식 사용자 가이드에서 확인하세요.
{% endhint %}
