---
tags:
  - secure-key-manager
---

# User Access Key 토큰으로 Secure Key Manager API 호출하기

## 시작하기 전에

NHN Cloud는 서비스와 리소스를 외부 시스템이나 사용자 애플리케이션에서 제어하고 연동할 수 있도록 Public API를 제공합니다. Public API를 호출하려면 요청자가 정당한 사용자임을 증명하는 인증 절차를 거쳐야 합니다. NHN Cloud는 API 인증 방법으로 용도에 따라 User Access Key 토큰, IaaS 토큰, User Access Key, Appkey, 프로젝트 통합 Appkey, S3 API 자격 증명을 지원합니다.

서비스마다 지원하는 인증 방식이 다르므로, 사용할 API가 어떤 인증 방식을 지원하는지 [인증 방식 지원 현황](https://docs.nhncloud.com/ko/nhncloud/ko/public-api/supported-authentication-methods)에서 먼저 확인해야 합니다.

이 가이드에서는 NHN Cloud의 키 관리 서비스 Secure Key Manager에 기밀 데이터를 등록한 뒤 Secure Key Manager API v1.3을 사용해 조회하는 시나리오를 진행합니다. 이를 위해 User Access Key 토큰을 발급받고 API 인증을 수행합니다. 토큰 발급과 API 인증 방법은 User Access Key 토큰을 지원하는 다른 서비스에도 그대로 적용할 수 있습니다.

<img src="../.gitbook/assets/skm-api-call-with-user-access-key-token-flow.svg" alt="" width="100%">

## 사전 준비하기

- Secure Key Manager 서비스가 활성화되어 있어야 합니다. 서비스 활성화 방법은 [프로젝트 서비스 활성화 가이드](https://docs.nhncloud.com/ko/nhncloud/ko/console-guide/#guide-to-enabling-project-services)를 참고하세요.
- API 호출을 위해 `curl`이 설치된 터미널 환경이 필요합니다.

{% stepper %}

{% step %}
### 키 저장소 생성하기

키 저장소는 암호화 키와 접근 제어 정보를 묶어서 관리하는 단위입니다. 기밀 데이터를 등록하려면 먼저 키 저장소를 만들어야 합니다.

1. NHN Cloud 콘솔에서 **Security > Secure Key Manager**를 클릭하세요.

2. **키 저장소** 탭의 키 저장소 목록 위에서 **+** 버튼을 클릭하세요.

3. **키 저장소 추가** 창에서 다음과 같이 입력합니다.
    - **이름**: 키 저장소를 식별할 이름을 입력합니다. 이 가이드에서는 `my-keystore`를 입력합니다.
    - **설명**: 키 저장소의 용도를 입력합니다.
    - **인증 방법**: 키 저장소에 접근할 클라이언트의 인증 방법을 선택합니다. **IPv4 주소**, **MAC 주소**, **클라이언트 인증서** 중 하나 이상을 선택합니다. 이 가이드에서는 **IPv4 주소**를 선택합니다.
    - **인증 방식 결합**: 인증 방법을 여러 개 선택한 경우 결합 방식을 지정합니다. 이 가이드에서는 기본값인 <strong>모두 통과(AND)</strong>를 그대로 둡니다.

4. **추가**를 클릭하세요.

{% endstep %}

{% step %}
### 접근 제어 설정하기

Secure Key Manager는 등록된 IP 주소에서만 API 호출을 허용합니다. API를 호출할 환경의 공인 IPv4 주소를 등록해야 이후 단계에서 API 호출이 정상적으로 동작합니다.

1. 키 저장소 목록에서 방금 생성한 키 저장소를 클릭하세요.

2. **IPv4 주소 관리** 탭을 클릭하세요.

3. **+ IPv4 주소 추가**를 클릭하세요.

4. **IPv4 주소 추가** 창에서 API를 호출할 환경의 공인 IPv4 주소를 입력한 뒤 **추가**를 클릭하세요.

{% endstep %}

{% step %}
### 기밀 데이터 등록하기

API로 조회할 기밀 데이터를 키 저장소에 등록합니다.

1. **키 관리** 탭을 클릭하세요.

2. **+ 키 추가**를 클릭하세요.

3. **키 추가** 창에서 다음과 같이 입력합니다.
    - **유형**: 기본값인 **기밀 데이터**를 선택합니다.
    - **이름**: `my-secret`을 입력합니다.
    - **데이터**: 저장할 값을 입력합니다. 이 가이드에서는 `my-api-key-12345`를 입력합니다.

4. **추가**를 클릭하세요. **키 관리** 탭의 목록에 방금 등록한 기밀 데이터가 표시됩니다. **아이디** 열의 값을 복사해 두세요. 이후 API 호출 시 이 값을 `{keyid}`로 사용합니다.
{% endstep %}

{% endstepper %}

## 토큰 발급 및 API 호출하기

{% stepper %}

{% step %}
### Appkey 확인하기

Secure Key Manager API를 호출하려면 서비스 Appkey가 필요합니다. Appkey는 API 요청 URL에 포함되어 프로젝트와 서비스를 식별합니다.

1. NHN Cloud 콘솔에서 **Security > Secure Key Manager**를 클릭하세요.

2. 콘솔 왼쪽 메뉴에서 **URL & Appkey**를 클릭하세요.

3. **URL & Appkey - Secure Key Manager** 창에서 **Appkey** 오른쪽의 **복사**를 클릭하세요. 이후 API 호출 시 이 값을 `{appkey}`로 사용합니다.

{% endstep %}

{% step %}
### User Access Key 발급하기

User Access Key는 토큰 발급에 필요한 인증 키입니다. Secret Access Key와 함께 사용합니다.

1. NHN Cloud 콘솔 왼쪽 상단의 메뉴(☰)를 클릭한 뒤 **역할 및 관리 > API 보안 설정**을 클릭하세요.

2. **+ User Access Key 생성**을 클릭하세요.

3. **User Access Key 생성** 창에서 토큰 형식과 토큰 유효 시간을 설정합니다. 이 가이드에서는 기본값인 **기본** 형식과 Opaque 토큰의 **24시간**을 그대로 사용합니다. **생성**을 클릭하세요.

4. **User Access Key 발급 완료** 창에서 **Secret Access Key**의 **복사**를 클릭해 안전한 곳에 저장하세요. 창을 닫은 뒤에는 다시 확인할 수 없으며, 잊어버린 경우 재생성해야 합니다.

{% hint style="warning" %}
User Access Key 또는 Secret Access Key가 유출되었거나 유출이 의심되는 경우 해당 키를 즉시 폐기하고 새로 발급받아야 합니다.
{% endhint %}

{% endstep %}

{% step %}
### User Access Key 토큰 발급하기

앞서 발급받은 User Access Key와 Secret Access Key로 Bearer 토큰을 발급합니다. 인증 서버에 `POST` 요청을 보내면 API 호출에 사용할 토큰이 반환됩니다.

다음 curl 명령에서 `{UserAccessKeyID}`와 `{SecretAccessKey}`를 실제 값으로 교체한 뒤 실행하세요.

```sh
curl -X POST "https://oauth.api.nhncloudservice.com/oauth2/token/create" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -u "{UserAccessKeyID}:{SecretAccessKey}" \
  -d "grant_type=client_credentials"
```

요청이 성공하면 다음과 같은 응답이 반환됩니다.

```json
{
    "access_token": "{access_token}",
    "token_type": "Bearer",
    "expires_in": 86400
}
```

`access_token` 값을 복사해 두세요. 다음 단계에서 API 호출 시 인증 헤더에 사용합니다.

{% hint style="info" %}
Opaque 토큰의 유효 시간은 기본 86,400초(24시간)이며, **API 보안 설정** 페이지에서 60초~86,400초 범위 내에서 변경할 수 있습니다.
{% endhint %}

{% endstep %}

{% step %}
### 기밀 데이터 조회 API 호출하기

발급받은 토큰을 `X-NHN-Authorization` 헤더에 담아 Secure Key Manager API를 호출합니다. `{appkey}`, `{keyid}`, `{access_token}`을 앞서 복사한 실제 값으로 교체하세요.

```sh
curl -X GET "https://api-keymanager.nhncloudservice.com/keymanager/v1.3/appkey/{appkey}/secrets/{keyid}" \
  -H "X-NHN-Authorization: Bearer {access_token}"
```

요청이 성공하면 다음과 같은 응답이 반환됩니다.

```json
{
    "header": {
        "resultCode": 0,
        "resultMessage": "success",
        "isSuccessful": true
    },
    "body": {
        "secret": "my-api-key-12345"
    }
}
```

`body.secret`에 앞서 등록한 기밀 데이터가 포함되어 있으면 정상적으로 조회된 것입니다.

{% hint style="info" %}
Secure Key Manager API의 전체 파라미터 명세는 [Secure Key Manager API v1.3 가이드](https://docs.nhncloud.com/ko/Security/Secure%20Key%20Manager/ko/api-guide-v1.3/)를 참고하세요. User Access Key 토큰 인증은 API v1.3에서만 지원합니다.
{% endhint %}

{% endstep %}

{% endstepper %}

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
      <td><h4><i class="fa-fingerprint">:fingerprint:</i></h4></td>
      <td><strong>다른 인증 방법 사용</strong></td>
      <td>MAC 주소나 클라이언트 인증서를 인증 방법으로 선택해 환경에 맞게 접근을 제어할 수 있습니다.</td>
      <td><a href="https://docs.nhncloud.com/ko/Security/Secure%20Key%20Manager/ko/getting-started/#register-authentication-information">https://docs.nhncloud.com/ko/Security/Secure%20Key%20Manager/ko/getting-started/#register-authentication-information</a></td>
    </tr>
    <tr>
      <td><h4><i class="fa-lock">:lock:</i></h4></td>
      <td><strong>인증 방법 조합</strong></td>
      <td>인증 방법을 여러 개 선택하고 AND로 결합하면 이중 인증으로 보안을 강화할 수 있습니다.</td>
      <td><a href="https://docs.nhncloud.com/ko/Security/Secure%20Key%20Manager/ko/getting-started/#create-a-key-store">https://docs.nhncloud.com/ko/Security/Secure%20Key%20Manager/ko/getting-started/#create-a-key-store</a></td>
    </tr>
  </tbody>
</table>

## 리소스 정리하기

실습 목적으로 따라한 경우, 더 이상 사용하지 않는 리소스를 삭제해 불필요한 과금을 방지합니다.

1. NHN Cloud 콘솔에서 **Security > Secure Key Manager**를 클릭하세요.

2. 키 저장소 목록에서 `my-keystore`를 클릭한 뒤 **키 관리** 탭에서 `my-secret`의 상세 정보 아이콘을 클릭하세요.

3. **키 상세 정보** 창에서 **삭제 요청**을 클릭하세요. 상태가 **삭제 예정**으로 변경됩니다.

4. **즉시 삭제**를 클릭하세요. 삭제 요청만 하고 즉시 삭제하지 않으면 7일 후 자동으로 삭제됩니다.

5. **키 저장소** 탭으로 돌아가 `my-keystore` 키 저장소의 **⋮**(더보기) 아이콘을 클릭한 뒤 **삭제**를 클릭하고, **키 저장소 삭제** 창에서 **확인**을 클릭하세요.

6. User Access Key를 삭제하려면 콘솔 왼쪽 상단의 메뉴(☰)를 클릭한 뒤 **역할 및 관리 > API 보안 설정**에서 해당 키의 **사용 중지**를 클릭하세요. **User Access Key 사용 중지 확인** 창에서 **사용 중지**를 다시 클릭하면 상태가 변경됩니다. 이후 **삭제**를 클릭한 뒤 확인 창에서 **확인**을 클릭하세요.

{% hint style="warning" %}
키 저장소를 삭제하면 저장소에 포함된 모든 키와 접근 제어 설정이 영구적으로 삭제됩니다.
{% endhint %}

## 용어 알아보기

<table data-full-width="false"><thead><tr><th width="168">용어</th><th width="600">설명</th></tr></thead><tbody><tr><td>인증</td><td>시스템에 접근한 사용자가 등록된 사용자인지를 확인하는 절차</td></tr></tbody></table>

***

{% hint style="info" %}
이 문서는 작성 시점을 기준으로 한 참고용 정보입니다. 실제 서비스 화면·기능 및 공식 [NHN Cloud 사용자 가이드](https://docs.nhncloud.com/ko/nhncloud/ko/overview/)의 내용과 다를 수 있으므로, 최신 정보는 공식 사용자 가이드에서 확인하세요.
{% endhint %}
