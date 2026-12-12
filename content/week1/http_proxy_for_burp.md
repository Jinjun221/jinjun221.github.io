# HTTP 통신과 프록시 이해

일상에서 우리가 웹 서비스를 이용할 때 웹 브라우저와 웹 서버 간에 요청과 응답을 주고받는 규칙을 HTTP라고 하며, 그 결과로 화면에 웹 페이지가 출력됩니다. 이번 장은 Burp Suite 도구를 이용하여 이러한 요청과 응답을 분석하기 앞서 우선 HTTP 통신 과정과 프록시 역할을 이해하고 넘어가려 합니다.

## HTTP 통신

클라이언트와 서버는 각각 역할이 존재합니다. **클라이언트는 서버에 리소스를 요청**하고, **서버는 클라이언트에 요청받은 리소스를 응답**합니다. 

```mermaid
sequenceDiagram
    participant 클라이언트;
    participant 서버;

클라이언트 ->> 서버: 요청;
서버 -->> 클라이언트: 응답;
```

> HTTP는 HTML 문서와 같은 리소스들을 가져올 수 있도록 해주는 프로토콜입니다. HTTP는 웹에서 이루어지는 모든 데이터 교환의 기초이며, 클라이언트-서버 프로토콜이기도 합니다.
>
> ["HTTP", MDN Web Docs](https://developer.mozilla.org/ko/docs/Web/HTTP/Guides/Overview)

네이버 홈페이지 접속을 단순한 예시로 HTTP 통신 과정을 설명하겠습니다.

1.사용자 PC 브라우저 주소창에 네이버 홈페이지 주소(`www.naver.com/index.html`)를 입력하여 접속을 시도합니다.

![네이버 접속 시도](src/html_trans_1.png)

2.이 과정에서 브라우저는 네이버 서버에 `index.html` 파일을 **요청**합니다.

![네이버 접속 요청](src/html_trans_2.png)

3.요청을 받은 네이버 서버는 `index.html` 파일을 찾아서 사용자 PC로 **응답**합니다.

![네이버 접속 응답](src/html_trans_3.png)

4.응답을 받은 사용자 PC는 브라우저를 통해 `index.html` 파일을 해석하여 네이버 홈페이지를 화면에 출력합니다.

![네이버 접속 완료](src/html_trans_4.png)

> [!NOTE] 핵심 요약:
> 클라이언트는 **요청**, 서버는 **응답**!

## Proxy

프록시는 클라이언트와 서버 사이에서 요청과 응답을 대신 전달하는 역할을 합니다. 이 과정에서 전달 내용을 확인하거나 변조할 수도 있습니다.

```mermaid
sequenceDiagram
    participant 클라이언트;
    participant 프록시;
    participant 서버;

클라이언트 ->> 프록시: 요청;
프록시 ->> 서버: 요청;
서버 -->> 프록시: 응답;
프록시 -->> 클라이언트: 응답;
```

> 프록시 서버란 인터넷 상의 여러 네트워크들에 접속할 때 중계 역할을 해주는 프로그램 또는 컴퓨터를 의미합니다.  
> ...  
> 프록시는 요청을 가로챈 뒤 응답을 되돌려줍니다. 이렇게 가로챈 요청을 전달하거나 하지 않거나, 수정할 수도 있습니다.
> 
> ["Proxy server", MDN Web Docs](https://developer.mozilla.org/ko/docs/Glossary/Proxy_server)

단순하게 "A와 B 중간에서 쪽지를 전달하는 친구"라고 생각해 봅시다.

![proxy](src/proxy1.png)

A가 B에게 쓴 쪽지를 프록시에게 전달합니다.

![proxy](src/proxy2.png)

쪽지를 전달받은 프록시는 쪽지의 내용을 확인할 수 있습니다.

![proxy](src/proxy3.png)

그리고 B에게 전달합니다.

![proxy](src/proxy4.png)

쪽지가 갔으면 답장이 와야겠죠?

![proxy](src/proxy5.png)

B에게 전달받은 답장의 내용도 확인할 수 있습니다.

![proxy](src/proxy6.png)

**변조** 또한 가능하죠.

![proxy](src/proxy7.png)

마지막으로 답장을 A에게 전해주면 A와 B 간의 통신을 마칩니다.

![proxy](src/proxy8.png)

> [!NOTE] 핵심 요약:
> 중간 전달자는 오고가는 메시지를 확인할 수 있고 변조도 가능하다.
