
첫날 알아본 3Scale은 자료가 많이 없어서 어떤 플랫폼인가 정도만 알 수있었다.

내가 알아본 3scale API Management Platform 은 말 그대로 API를 관리해주는 플랫폼 같다.

오늘은 3scale Architecture 위주로 개념을 공부해보려 한다.

![3Scale](https://miro.medium.com/max/576/1*ehVo0DsAU9br64YCHYEc4A.png)


1. APIcast API Gateway
3scale은 APIcast라는 NGINX기반의 API Gateway를 사용한다. 이 Gateway는 API 관리 정책 실행 처리 (트래픽 관리)를 수행한다.
Docker Image로 제공되기 때문에 Openshift와 같은 도커 컨테이너 환경에서 어디든 배포 가능하다.

2. API Manager
API 관리 정책 구성, 분석, 청구하는 기능을 제공한다. 사용자는 Admin Portal을 통해서 UI로 정책 등을 정의 가능하며, 이 API Manager에서 정의한 정책을 실제로 API Gateway가 실행한다. 이 API manager도 도커 이미지화 되어 있으며 현재는 Openshift Container Platform 위에서만 구동 가능하다.

3. Developer Portal
공급자가 소비자(개발자)에게 API를 노출하고 제공 할 수 있게 하는 포탈이다. 개발자는 이 포탈을 통해 API를 확인하고 사용할 수 있다. 물론 회원 가입 등을 통해 가입된 개발자만 활용하도록 구성할 수 있다. 컨텐츠 관리 시스템(CMS)과 Interactive API 문서(ActiveDocs, Swagger 등)를 제공하며, 표준 웹 기술을 기반으로 하므로 쉽게 자신의 회사에 맞게 커스터마이징이 가능하다.
