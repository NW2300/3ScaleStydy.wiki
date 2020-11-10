![](https://miro.medium.com/max/875/1*yVtE1pkHgzP68HR-Su9aYw.png)

정보를 찾아보는중 유용한 시스템 흐름도를 찾았다.
API 소비자와 공급자간에 손쉬운 엔드 투 엔드 (end-to-end) 청구를 구현할 수 있도록 기능을 제공한다. 뿐만 아니라 Stripe, Braintree / PayPal, Adyen 등 결제 솔루션과 통합할 수 있도록 지원한다.
결국 시스템 흐름도를 정리해보면 다음과 같다.

. API 공급자는 자신의 회사 내에서 만든 API를 Developer Portal에 등록하고 이에 사용법/명세 등을 등록한다.

. API Manager에서 제공하는 Admin portal를 통해 사용량이나 인증, 과금 등의 정책을 정한다. 이 정책은 API Gateway에 반영된다.

. API 사용자 (개발자)는 인증 후 개발자 포탈에 들어가서 API 활용법을 익히고, 테스트도 하고 자신의 App 내에 API를 호출 하는 등 연계한다.

. 인증된 Developer App이 API Gateway를 통해 API를 호출하게 되며, API Gateway는 이 호출이 정상적이고 인가된 호출인지 확인 후 Back-End 시스템에 전달 후 API 응답을 보내게 된다.

. API Gateway에 들어오는 트래픽 유입, 활용 사용자, App, 사용률 등은 모두 API Manager로 보내서 관리자가 분석할 수 있도록 제공한다.
