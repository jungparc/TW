---
layout:
  width: default
  title:
    visible: false
  description:
    visible: false
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
tags:
  - cloud-monitoring
---

# Cloud Monitoring에서 임계치 기반 알림 설정하기

## 시작하기 전에

Cloud Monitoring은 인스턴스를 비롯한 NHN Cloud 리소스의 시스템 및 서비스 지표를 자동으로 수집하고 알림을 제공하는 서비스입니다. 대시보드와 차트를 생성해 실시간으로 지표를 조회할 수 있으며, 임계치를 설정해 이를 초과한 지표에 대한 알림을 이메일, SMS 등으로 전파할 수 있습니다.

여기에서는 인스턴스의 CPU 사용률에 임계치 기반 알림을 설정하고, 임계치를 초과하면 등록된 알림 수신 그룹에 이메일이나 SMS로 알림을 받을 수 있도록 구성하는 방법을 살펴봅니다.

<img src="../.gitbook/assets/cloud-monitoring-alarm-policy-architecture.svg" alt="인스턴스의 모니터링 Agent가 수집한 지표를 Cloud Monitoring으로 전송하고, CPU 사용률 80% 이상이 5분 지속되는 조건을 충족하면 알림 발생 이력에 기록된 뒤 알림 수신 그룹의 수신자에게 이메일·SMS로 발송되는 구성" width="100%">

## 사전 준비하기

- Cloud Monitoring은 프로젝트 생성 시 기본으로 제공되는 서비스이므로 별도 활성화가 필요하지 않습니다.
- 알림을 설정할 인스턴스가 하나 이상 생성되어 있어야 합니다.
- 알림을 수신할 **알림 수신 그룹**이 프로젝트에 등록되어 있어야 합니다. 알림 수신 그룹은 **프로젝트 관리 > 알림 수신 그룹**에서 생성할 수 있습니다. 자세한 내용은 [콘솔 가이드](https://docs.nhncloud.com/ko/nhncloud/ko/console-guide/#project-alarm-group)를 참고하세요.

## 알림 생성하기

1. NHN Cloud 콘솔에서 **Monitoring > Cloud Monitoring**을 클릭하세요.
2. 왼쪽 메뉴에서 **알림 관리**를 선택한 뒤 **알림 설정** 탭에서 **+ 알림 생성**을 클릭하세요.

{% stepper %}

{% step %}
### 기본 정보 입력하기

**기본 정보** 영역에서 알림의 기본 정보를 입력합니다.
* **이름**: 알림을 식별할 수 있는 이름을 입력합니다. 최대 40자까지 입력할 수 있습니다. 운영 중 알림이 여러 개 쌓이므로 대상과 조건을 한눈에 알 수 있는 이름이 좋습니다(예: `web-server-cpu-high`).
* **설명**: 알림의 목적이나 조건을 간단히 입력합니다. 최대 100자까지 입력할 수 있습니다.
* **대상 유형**: **지표**를 선택합니다.
* **서비스**: 모니터링할 서비스를 선택합니다. 이 시나리오에서는 **Instance**를 선택합니다.
{% endstep %}

{% step %}
### 알림 조건 설정하기

**알림 설정** 영역에서 어떤 지표가 어떤 조건을 충족하면 알림을 발생시킬지 정합니다.

1. **유형** 목록에서 **CPU** 또는 <strong>CPU (New)</strong>를 선택하세요. 인스턴스에 설치된 모니터링 Agent에 따라 선택할 유형이 다릅니다.
   - 기존 Agent(`toast-sysmon`): **CPU**
   - 신규 Agent(`nhncloud-telegraf`): **CPU (New)**

   Instance 서비스의 유형에는 CPU, Memory, Disk, Network, System, Process, Swap 등이 있으며, 신규 Agent가 설치된 인스턴스의 경우 CPU (New), Memory (New) 등 "(New)" 유형도 표시됩니다.

{% hint style="info" %}
인스턴스에 설치된 모니터링 Agent를 확인하려면 인스턴스에 접속해 다음 명령어를 실행하세요.

* Linux: `sudo systemctl status nhncloud-telegraf`(신규 Agent) 또는 `sudo systemctl status toast-sysmon`(기존 Agent)
* Windows: `Get-Service -Name "nhncloud-telegraf"`(신규 Agent) 또는 `Get-Process -Name "toastmon"`(기존 Agent)

실행 결과가 `active (running)` 또는 `Running`이면 해당 Agent가 설치되어 동작 중입니다. 두 Agent가 동시에 실행 중일 수 있으며, 이 경우 두 유형의 지표가 모두 수집됩니다. 자세한 내용은 [Instance 신규 지표 연동 가이드](https://docs.nhncloud.com/ko/Monitoring/Cloud%20Monitoring/ko/new-instance-metric/)를 참고하세요.
{% endhint %}

2. **지표** 목록에서 **CPU 사용률**을 선택하세요. **유형**을 <strong>CPU (New)</strong>로 선택한 경우 <strong>CPU 사용률 (%)</strong>로 표시됩니다.

   지표를 선택하면 하단에 필터와 조건을 설정하는 영역이 나타납니다. **CPU (New)** 유형을 선택한 경우 **집계** 항목이 추가로 표시됩니다. 기본값(**사용 안 함**)을 그대로 두세요.

3. (선택) **필터**를 설정합니다. 특정 인스턴스나 리전에만 알림을 적용하려면 **+ 추가**를 클릭해 필터를 설정한 뒤 **저장**을 클릭하세요.
   - **레이블**: **인스턴스** 또는 **리전**을 선택합니다.
   - **연산자**: `=`을 선택합니다.
   - **조건**: 대상 인스턴스 이름 또는 리전 코드를 선택합니다.

   필터는 설정하지 않아도 됩니다. 필터를 설정하지 않으면 해당 서비스의 모든 인스턴스에 알림이 적용됩니다.

4. **조건**에서 알림 발생 조건을 설정합니다.
   - **비교 방법**: `>=`(이상)을 선택합니다.
   - **임계치**: `80`을 입력합니다. 소수점도 입력할 수 있습니다.
   - **지속 시간**: `5`를 입력합니다. 단위는 분입니다.
   - **저장**을 클릭합니다.

   이 설정은 CPU 사용률이 80% 이상인 상태가 5분 이상 지속되면 알림을 발생시킵니다. 일시적인 부하 급증으로 불필요한 알림이 발생하는 것을 방지하려면 지속 시간을 적절히 설정하세요.

{% hint style="info" %}
비교 방법은 `>`(초과), `<`(미만), `>=`(이상), `<=`(이하), `=`(같음), `!=`(같지 않음)을 지원합니다. 조건을 저장한 뒤 **추가**를 클릭하면 하나의 지표에 조건을 여러 개 추가할 수 있으며, 지표 항목도 복수로 선택할 수 있습니다.
{% endhint %}

{% endstep %}

{% step %}
### 알림 수신 대상 지정하기

**알림 수신 대상** 영역에서 알림을 받을 수신 그룹을 선택합니다.

목록에서 알림을 수신할 그룹을 클릭하세요. 선택한 그룹은 **선택한 알림 수신 대상**에 표시됩니다. 1개 이상의 수신 그룹을 선택해야 합니다.

수신 그룹에 등록된 멤버에게 이메일과 SMS로 알림이 발송됩니다.

{% hint style="info" %}
* 알림 수신 그룹은 **프로젝트 관리 > 알림 수신 그룹**에서 관리할 수 있습니다. 자세한 내용은 [콘솔 가이드](https://docs.nhncloud.com/ko/nhncloud/ko/console-guide/#project-alarm-group)를 참고하세요.
* 웹훅으로 알림을 받으려면 알림 수신 그룹에 **사용자 정의 웹훅**을 설정하세요. 기본 웹훅은 Cloud Monitoring에서 지원하지 않습니다.
{% endhint %}

모든 설정을 완료했다면 화면 하단의 **저장**을 클릭하세요. **알림 설정** 목록에 생성한 알림이 추가됩니다.
{% endstep %}

{% endstepper %}

## 동작 확인하기

알림이 정상적으로 동작하는지 확인하려면 다음을 수행합니다.

1. **알림 관리 > 알림 설정** 탭에서 생성한 알림의 **알림 사용 여부** 토글이 활성화되어 있는지 확인합니다.
2. **알림 발생 이력** 탭으로 이동합니다. 알림명, 알림 상태, 지표 항목, 발생 시간 등의 필터로 이력을 조회할 수 있습니다. 이력이 보이지 않으면 **초기화**를 클릭한 뒤 **검색**을 클릭하세요.
3. 설정한 조건이 충족되면 알림 발생 이력에 기록이 추가됩니다. 각 이력에서 **보기**를 클릭하면 발생 일시, 지속 시간, 결괏값, 발생 위치, 알림 발송 결과를 상세하게 확인할 수 있습니다.

{% hint style="info" %}
* 테스트를 위해 임계치를 낮게(예: CPU 사용률 0% 이상, 지속 시간 1분) 설정하면 알림이 빠르게 발생하므로 동작을 확인한 뒤 원래 값으로 수정하세요.
* 조건이 충족되는데도 알림 발생 이력에 기록이 추가되지 않으면 인스턴스의 지표가 수집되고 있는지 확인하세요. 지표는 인스턴스에 설치된 모니터링 Agent가 수집해 Cloud Monitoring으로 전송합니다.
  * 알림을 수정하는 화면에서 **필터**의 **조건**에 <strong>선택할 수 있는 값이 없습니다.</strong>가 표시되면 선택한 유형의 지표가 수집되지 않는 것입니다. 기존 Agent는 CPU, Memory 등의 유형을, 신규 Agent는 CPU (New), Memory (New) 등 (New) 유형의 지표를 수집하므로 다른 쪽 유형을 선택해 보세요.
  * 인스턴스에 접속해 모니터링 Agent가 실행 중인지 확인합니다. Linux에서는 `systemctl status nhncloud-telegraf`(신규 Agent) 또는 `systemctl status toast-sysmon`(기존 Agent), Windows에서는 `Get-Service -Name "nhncloud-telegraf"` 또는 `Get-Service -Name "toastmon"`으로 확인할 수 있습니다.
  * 신규 Agent의 설치 방법과 Agent별 지원 지표는 [Instance 신규 지표 연동 가이드](https://docs.nhncloud.com/ko/Monitoring/Cloud%20Monitoring/ko/new-instance-metric/)를 참고하세요.
{% endhint %}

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
      <td><h4><i class="fa-memory">:memory:</i></h4></td>
      <td><strong>메모리·디스크 알림 추가</strong></td>
      <td>같은 방법으로 리소스 유형을 <strong>Memory</strong>나 <strong>Disk</strong>로 변경하면 메모리 사용률, 디스크 사용률에 대한 알림도 설정할 수 있습니다.</td>
      <td><a href="https://docs.nhncloud.com/ko/Monitoring/Cloud%20Monitoring/ko/console-guide/#_12">https://docs.nhncloud.com/ko/Monitoring/Cloud%20Monitoring/ko/console-guide/#_12</a></td>
    </tr>
    <tr>
      <td><h4><i class="fa-sliders">:sliders:</i></h4></td>
      <td><strong>여러 조건 조합</strong></td>
      <td>하나의 알림에 CPU 사용률과 메모리 사용률 지표를 함께 추가하면 두 지표를 동시에 감시할 수 있습니다.</td>
      <td><a href="https://docs.nhncloud.com/ko/Monitoring/Cloud%20Monitoring/ko/console-guide/#_12">https://docs.nhncloud.com/ko/Monitoring/Cloud%20Monitoring/ko/console-guide/#_12</a></td>
    </tr>
    <tr>
      <td><h4><i class="fa-chart-line">:chart-line:</i></h4></td>
      <td><strong>위젯에서 빠르게 알림 만들기</strong></td>
      <td>대시보드 위젯의 더 보기 메뉴에서 서비스, 지표, 필터가 미리 입력된 상태로 알림을 생성할 수 있습니다.</td>
      <td><a href="https://docs.nhncloud.com/ko/Monitoring/Cloud%20Monitoring/ko/console-guide/#_10">https://docs.nhncloud.com/ko/Monitoring/Cloud%20Monitoring/ko/console-guide/#_10</a></td>
    </tr>
  </tbody>
</table>

## 리소스 정리하기

실습 목적으로 따라한 경우, 더 이상 사용하지 않는 알림을 삭제합니다.

1. NHN Cloud 콘솔에서 **Monitoring > Cloud Monitoring**을 클릭하세요.
2. **알림 관리 > 알림 설정** 탭에서 삭제할 알림을 선택하고 **알림 삭제**를 클릭하세요.

사전 준비에서 알림 수신 그룹을 새로 만들었다면 **프로젝트 관리 > 알림 수신 그룹**에서 삭제하세요.

## 용어 알아보기

<table data-full-width="false"><thead><tr><th width="168">용어</th><th width="600">설명</th></tr></thead><tbody><tr><td>임계치</td><td>알림을 발생시키는 기준값입니다. 지표가 설정한 비교 조건(이상, 이하, 초과, 미만 등)을 충족하면 알림이 발생합니다.</td></tr><tr><td>리소스 유형</td><td>모니터링 지표를 분류하는 상위 카테고리입니다. Instance 서비스의 경우 CPU, Memory, Disk, Network 등이 있습니다.</td></tr><tr><td>지표</td><td>리소스 유형 하위의 개별 모니터링 항목입니다. 예를 들어 CPU 리소스 유형에는 CPU 사용률, CPU 평균 부하 등의 지표가 있습니다.</td></tr><tr><td>모니터링 Agent</td><td>인스턴스에 설치되어 시스템 지표를 수집하고 Cloud Monitoring으로 전송하는 프로그램입니다. 기존 Agent와 신규 Agent가 있으며, 종류에 따라 수집하는 지표가 다릅니다.</td></tr><tr><td>필터</td><td>알림 적용 범위를 특정 인스턴스나 리전으로 좁히는 조건입니다. 설정하지 않으면 해당 서비스의 모든 인스턴스에 알림이 적용됩니다.</td></tr><tr><td>지속 시간</td><td>조건 충족 상태가 유지되어야 알림이 발생하는 최소 시간(분 단위)입니다. 일시적인 부하 급증에 의한 불필요한 알림을 방지합니다.</td></tr><tr><td>알림 수신 그룹</td><td>알림을 받을 멤버를 묶어 관리하는 그룹입니다. **프로젝트 관리 > 알림 수신 그룹**에서 생성할 수 있습니다.</td></tr></tbody></table>

***

{% hint style="info" %}
이 문서는 작성 시점을 기준으로 한 참고용 정보입니다. 실제 서비스 화면·기능 및 공식 [NHN Cloud 사용자 가이드](https://docs.nhncloud.com/ko/nhncloud/ko/overview/)의 내용과 다를 수 있으므로, 최신 정보는 공식 사용자 가이드에서 확인하세요.
{% endhint %}
