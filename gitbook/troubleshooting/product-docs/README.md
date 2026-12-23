---
description: >-
  NHN Cloud를 사용하며 발생할 수 있는 문제를 증상에서 출발해 원인을 좁혀 나가는 과정을 단계별로 안내하는 가이드입니다. 콘솔 화면과
  로그에서 확인해야 할 항목과 원인에 따른 조치 방법을 다룹니다.
---

# 문제 해결

<figure><img src=".gitbook/assets/guide_cover_troubleshooting_light.png" alt=""><figcaption></figcaption></figure>

***

{% hint style="info" %}
**문제 해결**은 퍼블릭 클라우드 환경에서 확인된 사례를 기준으로 하며, 모든 문제를 다루지는 않습니다. 가이드에 없는 증상이거나 안내된 방법으로 해결되지 않는 경우 [문의하기](https://www.nhncloud.com/kr/support/inquiry)로 문의하세요.
{% endhint %}

## 자주 찾는 증상

지금 겪고 있는 증상과 같은 제목을 찾아 문제를 해결하세요.

<table data-view="cards"><thead><tr><th><select multiple><option value="rul4OcxvuRrz" label="Compute" color="blue"></option><option value="JA7bsV7OdYaL" label="Network" color="blue"></option><option value="U7JTO1FFSGUQ" label="Database" color="blue"></option><option value="5aoJurXL2UPF" label="Content Delivery" color="blue"></option></select></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><span data-option="rul4OcxvuRrz">Compute</span></td><td><h4>인스턴스 생성이 실패합니다</h4></td><td><a href="https://practice.nhncloud.com/troubleshooting/compute/instance-creation-failed">https://practice.nhncloud.com/troubleshooting/compute/instance-creation-failed</a></td></tr><tr><td><span data-option="JA7bsV7OdYaL">Network</span></td><td><h4>Load Balancer 멤버가 INACTIVE로 표시됩니다</h4></td><td><a href="https://practice.nhncloud.com/troubleshooting/network/lb-healthcheck-inactive-member-troubleshooting">https://practice.nhncloud.com/troubleshooting/network/lb-healthcheck-inactive-member-troubleshooting</a></td></tr><tr><td><span data-option="rul4OcxvuRrz">Compute</span></td><td><h4>인스턴스에 SSH로 접속되지 않습니다</h4></td><td><a href="https://practice.nhncloud.com/troubleshooting/compute/instance-ssh-connection-failed">https://practice.nhncloud.com/troubleshooting/compute/instance-ssh-connection-failed</a></td></tr><tr><td><span data-option="U7JTO1FFSGUQ">Database</span></td><td><h4>RDS for MySQL에서 예기치 않은 장애 조치가 발생합니다</h4></td><td><a href="https://practice.nhncloud.com/troubleshooting/database/rds-ha-unexpected-failover">https://practice.nhncloud.com/troubleshooting/database/rds-ha-unexpected-failover</a></td></tr><tr><td><span data-option="rul4OcxvuRrz">Compute, </span><span data-option="JA7bsV7OdYaL">Network</span></td><td><h4>인스턴스 간 내부 통신에 실패합니다</h4></td><td><a href="https://practice.nhncloud.com/troubleshooting/network/instance-internal-communication-failure">https://practice.nhncloud.com/troubleshooting/network/instance-internal-communication-failure</a></td></tr><tr><td><span data-option="5aoJurXL2UPF">Content Delivery</span></td><td><h4>CDN 인증서 발급·갱신에 실패합니다</h4></td><td><a href="https://practice.nhncloud.com/troubleshooting/content-delivery/cdn-certificate-renewal-failed">https://practice.nhncloud.com/troubleshooting/content-delivery/cdn-certificate-renewal-failed</a></td></tr></tbody></table>

## 찾는 증상이 없다면

찾는 증상과 관련된 서비스 사양이나 자세한 API 정보는 [**NHN Cloud 사용자 가이드**](https://docs.nhncloud.com/ko/nhncloud/ko/overview/)에서 확인할 수 있습니다.

그래도 해결되지 않는다면 [**문의하기**](https://www.nhncloud.com/kr/support/inquiry)로 알려주세요.

## 문의하기 전 확인하세요

* [x] 리전과 프로젝트 — 작업 중인 리소스의 리전과 프로젝트를 확인하세요. 같은 리전이라도 프로젝트가 다르면 리소스가 보이지 않을 수 있습니다.
* [x] 권한 _—_ 계정에 작업 권한이 있는지 확인하세요.
* [x] 쿼터 — 프로젝트의 쿼터가 남아있는지 확인하세요.
* [x] 공지 사항 — 점검이나 장애 안내가 있는지 확인하세요.
