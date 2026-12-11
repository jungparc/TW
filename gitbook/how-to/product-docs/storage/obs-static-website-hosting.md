---
tags:
  - storage
  - container
---

# Object Storage에 정적 웹사이트 호스팅하기

## 시작하기 전에

Object Storage는 데이터를 오브젝트 단위로 저장하는 스토리지 서비스입니다. 컨테이너에 올린 파일은 HTTP로 바로 내려받을 수 있어, 별도의 웹 서버 없이 그 자체로 웹사이트를 서비스할 수 있습니다.

프론트엔드 빌드 결과물을 외부에 공개하려면 보통 인스턴스를 만들고 웹 서버를 설치해야 하지만, 서버에서 실행할 로직이 없는 사이트라면 그 과정이 모두 불필요합니다. 마케팅 랜딩 페이지, 문서 사이트, 빌드를 마친 SPA(single page application)처럼 HTML, CSS, JS만으로 완결되는 사이트가 여기에 해당합니다.

여기에서는 빌드한 정적 파일을 Object Storage 컨테이너에 올려 외부에서 접속할 수 있는 웹사이트로 공개하는 방법을 살펴봅니다.

<img src="../.gitbook/assets/obs-static-website-hosting-flow.svg" alt="" width="100%">

## 사전 준비하기

* NHN Cloud 콘솔에서 Object Storage 서비스가 활성화되어 있어야 합니다.
* 배포할 정적 파일을 준비합니다. 시작 페이지로 사용할 `index.html`이 반드시 필요합니다.
* 오류 페이지를 함께 준비합니다. **오류 페이지 파일 이름에는 규칙이 있습니다.** [정적 파일 업로드하기](obs-static-website-hosting.md#정적-파일-업로드하기)의 예시 파일을 그대로 사용할 수 있습니다.

## 컨테이너 만들기

정적 웹사이트 한 개가 컨테이너 한 개에 대응합니다. 컨테이너 이름이 웹사이트 URL의 경로에 그대로 들어가므로, 사이트를 식별할 수 있는 이름으로 만듭니다.

1. NHN Cloud 콘솔에서 **Storage > Object Storage**를 클릭하세요.
2. **+ 컨테이너 생성**을 클릭하세요.
3. 컨테이너 정보를 입력합니다.
   * **이름**: `my-landing-page`처럼 사이트를 알아볼 수 있는 이름을 입력합니다. 3\~63자의 영문 소문자, 숫자, `-`, `.`, `+`만 사용할 수 있고 시작과 끝은 문자 또는 숫자여야 합니다.
   * **접근 정책**: **PUBLIC**을 선택합니다. 정적 웹사이트는 접근 정책이 PUBLIC인 컨테이너에만 설정할 수 있습니다. PRIVATE로 만들면 다음 단계에서 정적 웹사이트 설정 자체가 비활성 상태가 됩니다.
   * **스토리지 클래스**: **Standard**를 선택합니다. 웹사이트 파일은 방문자가 있을 때마다 읽히므로 상시 조회에 적합한 클래스를 사용합니다.
   * **객체 잠금 설정**, **암호화 설정**: **사용 안 함**을 그대로 둡니다. 누구나 읽을 수 있게 공개하는 파일이므로 보관 규정이나 암호화 대상이 아닙니다. 특히 암호화는 컨테이너를 만든 뒤에는 변경할 수 없습니다.

{% hint style="warning" %}
접근 정책이 PUBLIC이면 누구나 Public URL로 이 컨테이너의 오브젝트에 접근할 수 있습니다. 인증이 필요한 파일이나 비공개 데이터는 이 컨테이너에 올리지 않습니다.
{% endhint %}

입력을 마친 다음 **확인**을 클릭하세요.

## 정적 파일 업로드하기

업로드할 파일이 이미 있다면 그대로 사용합니다. 먼저 동작만 확인하려면 다음 두 파일로 따라할 수 있습니다.

`index.html`은 방문자가 처음 보는 시작 페이지입니다.

```html
<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8">
  <title>내 웹사이트</title>
</head>
<body>
  <h1>내 웹사이트에 오신 것을 환영합니다</h1>
  <p>이 페이지는 NHN Cloud Object Storage에서 호스팅합니다.</p>
</body>
</html>
```

`404error.html`은 없는 주소로 접속했을 때 보여줄 오류 페이지입니다. **파일 이름을** `404error.html`**로 저장하세요.** 콘솔에 입력하는 값은 `error.html`인데 파일 이름은 `404error.html`인 이유는 [정적 웹사이트 설정하기](obs-static-website-hosting.md#정적-웹사이트-설정하기)에서 설명합니다.

```html
<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8">
  <title>페이지를 찾을 수 없습니다</title>
</head>
<body>
  <h1>페이지를 찾을 수 없습니다</h1>
  <p>요청한 주소에 해당하는 페이지가 없습니다.</p>
</body>
</html>
```

1. 컨테이너 목록에서 방금 만든 컨테이너의 **이름**을 클릭하세요. 컨테이너 안의 오브젝트 목록으로 이동합니다.
2. **객체 업로드**를 클릭한 다음 공개할 파일을 선택하세요. `index.html`과 `404error.html`은 컨테이너 최상위에 둡니다.
3. `css`, `js`처럼 하위 경로가 있다면 **폴더 생성**으로 폴더를 만든 뒤 그 안에 업로드하세요. 빌드 결과물의 폴더 구조를 그대로 유지해야 HTML 안의 상대 경로가 깨지지 않습니다.

## 정적 웹사이트 설정하기

파일을 올렸더라도 아직은 각 파일의 URL로만 접근할 수 있습니다. 컨테이너 주소로 접속했을 때 시작 페이지를 보여주려면 인덱스 문서를 지정해야 합니다.

1. 컨테이너 목록에서 위에서 만든 컨테이너를 클릭해 하단 상세 정보를 열고 **기본 정보** 탭으로 이동하세요.

{% hint style="info" %}
컨테이너 **이름**을 클릭하면 오브젝트 목록으로 이동합니다. 상세 정보를 열려면 이름이 아닌 행의 다른 영역을 클릭하세요.
{% endhint %}

2. **정적 웹사이트** 항목의 **변경**을 클릭하세요.
3. **정적 웹사이트 설정 변경** 창에서 두 값을 입력합니다.
   * **인덱스 문서**: `index.html`을 입력합니다. 방문자가 경로 없이 컨테이너 주소로 접속하면 이 오브젝트를 반환합니다. 시작 페이지가 하위 폴더에 있다면 `site/index.html`처럼 폴더 경로를 포함해 입력합니다.
   * **오류 문서**: `error.html`을 입력합니다. 이 값은 파일 이름 전체가 아니라 **뒷부분**입니다. 실제로는 앞에 응답 코드가 붙은 `404error.html` 오브젝트를 찾습니다. 폴더 경로는 넣을 수 없습니다.

{% hint style="warning" %}
**오류 문서에 입력하는 값은 파일 이름이 아니라 접미사입니다.** 오류가 발생하면 Object Storage는 `{응답 코드}{입력한 접미사}` 이름의 오브젝트를 찾습니다. 즉 `error.html`을 입력했다면 실제로 업로드해야 하는 파일은 `404error.html`입니다.
{% endhint %}

입력을 마친 다음 **확인**을 클릭하세요.

| 오류 문서 입력값    | 발생한 오류 | Object Storage가 찾는 오브젝트 |
| ------------ | ------ | ----------------------- |
| `error.html` | 404    | `404error.html`         |
| `error.html` | 401    | `401error.html`         |
| `40x.html`   | 404    | `40440x.html`           |

응답 코드가 이름 앞에 붙으므로, 오류 문서 접미사는 `error.html`처럼 숫자를 포함하지 않는 이름으로 정하는 편이 혼동이 없습니다. 대응하려는 응답 코드에 맞게 오류 문서를 업로드해 사용할 수 있습니다. 오류 문서를 정의하지 않거나, 응답 코드에 맞는 오류 문서 오브젝트가 없다면 웹 브라우저의 기본 오류 문서가 표시됩니다.

## 동작 확인하기

정적 웹사이트 설정은 저장하는 즉시 반영되지만 화면에 결과가 보이지 않으므로, 브라우저로 직접 접속해 확인합니다.

1.  웹사이트 URL을 확인합니다. 컨테이너 목록의 **접근 정책** 열에서 해당 컨테이너 행의 **URL 복사**를 클릭합니다. 이 버튼은 접근 정책이 PUBLIC인 컨테이너에만 표시됩니다.

    URL을 직접 만들 수도 있습니다.

    ```
    {Object Store 엔드포인트}/{컨테이너 이름}/
    ```

    `{Object Store 엔드포인트}`는 컨테이너 목록 위쪽의 **API 엔드포인트 설정**을 클릭하면 **Object Store** 항목에서 확인할 수 있습니다. 한국(판교) 리전은 다음과 같은 형식입니다.

    ```
    https://kr1-api-object-storage.nhncloudservice.com/v1/{스토리지 계정}
    ```

{% hint style="info" %}
`{스토리지 계정}`은 `AUTH_`로 시작하는 문자열이며 Object Store 엔드포인트에 이미 포함되어 있습니다.
{% endhint %}

따라서 최종 URL은 다음과 같습니다.

````
```text
https://kr1-api-object-storage.nhncloudservice.com/v1/{스토리지 계정}/my-landing-page/
```
````

2\. 브라우저에서 이 URL로 접속해 `index.html`의 내용이 표시되는지 확인하세요. 파일 목록이 아니라 시작 페이지가 보이면 인덱스 문서가 적용된 것입니다.

3. 없는 경로를 일부러 입력해 오류 문서를 확인하세요. 예를 들어 `.../my-landing-page/no-such-page`로 접속했을 때 준비한 404 페이지가 표시되어야 합니다. 기본 오류 화면이 나온다면 `404error.html`을 업로드했는지 확인하세요.

## 응용하기

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><h4><i class="fa-globe">:globe:</i></h4></td><td><strong>CDN으로 전송 성능 개선</strong></td><td>방문자가 많거나 해외에서 접속하는 사이트라면 이 컨테이너를 원본으로 삼아 CDN을 연동합니다. 브라우저가 가까운 캐시 서버에서 파일을 받아 응답이 빨라지고, Object Storage로 향하는 요청 수도 줄어듭니다. CDN 콘솔에서 <strong>생성</strong>을 클릭한 다음 <strong>원본 타입</strong>을 <strong>오브젝트 스토리지</strong>로 선택하고, <strong>컨테이너</strong>의 리전과 이름을 입력해 <strong>검색</strong>하면 원본 서버 정보가 자동으로 입력됩니다. 접근 정책이 PUBLIC인 컨테이너만 원본 서버로 사용할 수 있습니다.</td><td><a href="https://docs.nhncloud.com/ko/Contents%20Delivery/CDN/ko/console-guide/#cdn">https://docs.nhncloud.com/ko/Contents%20Delivery/CDN/ko/console-guide/#cdn</a></td></tr><tr><td><h4><i class="fa-link">:link:</i></h4></td><td><strong>사용자 도메인으로 서비스</strong></td><td><code>www.example.com</code>처럼 소유한 도메인으로 사이트를 공개할 수도 있습니다. 컨테이너의 웹사이트 URL은 엔드포인트 뒤에 컨테이너 이름이 붙는 경로 형태라 도메인만 따로 연결할 수 없으므로, 위의 CDN 연동을 먼저 마친 다음 CDN의 <strong>도메인 별칭</strong>에 도메인을 등록해 소유권을 검증하고 CDN 서비스에 연동합니다. 그다음 사용 중인 DNS 서비스 제공 업체에서 이 도메인을 CDN 서비스 도메인으로 향하는 CNAME 레코드로 등록합니다. NHN Cloud DNS Plus를 사용한다면 DNS Zone에 레코드 세트를 추가하면 됩니다. HTTPS로 서비스하려면 인증서 발급이 함께 필요합니다.</td><td><a href="https://docs.nhncloud.com/ko/Contents%20Delivery/CDN/ko/console-guide/#alias_domain">https://docs.nhncloud.com/ko/Contents%20Delivery/CDN/ko/console-guide/#alias_domain</a></td></tr><tr><td><h4><i class="fa-terminal">:terminal:</i></h4></td><td><strong>배포 자동화</strong></td><td>빌드마다 콘솔에서 업로드하는 대신 Object Storage API나 S3 호환 API로 업로드하면 CI 파이프라인에 배포 단계를 넣을 수 있습니다. S3 호환 API를 사용하려면 컨테이너 목록 위쪽의 <strong>S3 API 자격 증명</strong>에서 자격 증명을 먼저 발급받습니다.</td><td><a href="https://docs.nhncloud.com/ko/Storage/Object%20Storage/ko/s3-api-guide/">https://docs.nhncloud.com/ko/Storage/Object%20Storage/ko/s3-api-guide/</a></td></tr></tbody></table>

## 리소스 정리하기

실습용으로 만든 컨테이너는 사용을 마치면 삭제하세요. 정적 웹사이트로 공개한 컨테이너는 접근 정책이 PUBLIC이므로, 그대로 두면 인터넷에 계속 공개된 상태로 남습니다.

{% hint style="info" %}
컨테이너는 그대로 두고 공개만 중단하려면 **기본 정보** 탭의 **접근 정책 설정 변경**에서 PRIVATE로 되돌리세요. 웹사이트가 더 이상 공개되지 않으며, 필요하면 다시 PUBLIC으로 변경할 수 있습니다. 접근 정책별 권한 차이는 [접근 정책 설정 가이드](https://docs.nhncloud.com/ko/Storage/Object%20Storage/ko/acl-guide/#role-based-access-console)를 참고하세요.
{% endhint %}

1. 컨테이너 목록에서 컨테이너를 선택한 다음 **컨테이너 비우기**를 클릭해 안에 있는 오브젝트를 모두 삭제하세요. 오브젝트가 남아 있으면 컨테이너를 삭제할 수 없습니다.
2. **컨테이너 삭제**를 클릭하세요.

{% hint style="warning" %}
컨테이너 비우기를 실행하면 컨테이너에 저장된 모든 오브젝트가 삭제되며 복구할 수 없습니다.
{% endhint %}

## 용어 알아보기

<table data-full-width="false"><thead><tr><th width="168">용어</th><th width="600">설명</th></tr></thead><tbody><tr><td>오브젝트 스토리지</td><td>데이터를 오브젝트 단위로 관리하는 데이터 스토리지로, 많은 양의 데이터를 저장할 수 있음</td></tr><tr><td>컨테이너</td><td>오브젝트 스토리지에서 최상위 폴더를 의미. 기본적으로 접근 권한 설정의 단위가 됨</td></tr><tr><td>오브젝트</td><td>오브젝트 스토리지의 기본적인 관리 단위</td></tr><tr><td>리전</td><td>독립적이고 지리적으로 격리된 서버의 물리적 위치</td></tr><tr><td>CDN</td><td>대용량 콘텐츠를 많은 사용자에게 빠르고 안정적으로 전송할 수 있는 NHN Cloud의 콘텐츠 전송 네트워크 서비스</td></tr><tr><td>DNS Plus</td><td>별도의 솔루션이나 서버를 설치하지 않고, 웹 콘솔에서 DNS를 제공할 수 있는 NHN Cloud의 DNS 서비스</td></tr><tr><td>DNS Zone</td><td>DNS가 서비스하는 호스트의 도메인 영역</td></tr><tr><td>레코드 세트</td><td>DNS Zone으로 서비스하는 호스트 정보로, 해당 영역에서 이름과 유형이 같은 DNS 레코드의 모음</td></tr></tbody></table>

***

{% hint style="info" %}
이 문서는 작성 시점을 기준으로 한 참고용 정보입니다. 실제 서비스 화면·기능 및 공식 [NHN Cloud 사용자 가이드](https://docs.nhncloud.com/ko/nhncloud/ko/overview/)의 내용과 다를 수 있으므로, 최신 정보는 공식 사용자 가이드에서 확인하세요.
{% endhint %}
