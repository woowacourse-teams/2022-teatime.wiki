aws에서 인바운드 규칙을 생성할 때, 기본 지식이 되는 VPC에 대한 학습

# VPN(Virtual Private Network)

우선 VPN부터 알아보자.

![https://user-images.githubusercontent.com/63579113/180640535-c7ac8866-2f7e-4681-8393-fbf73eb192e5.png](https://user-images.githubusercontent.com/63579113/180640535-c7ac8866-2f7e-4681-8393-fbf73eb192e5.png)

- 가상 사설망이라는 뜻
- 네트워크A와 네트워크B가 실제로 같은 네트워크 상에 있지만 논리적으로 다른 네트워크인 것처럼 동작하는 것

#VPC

![https://user-images.githubusercontent.com/63579113/180640565-baa938fb-ee1d-4243-b312-4c31159f7f16.png](https://user-images.githubusercontent.com/63579113/180640565-baa938fb-ee1d-4243-b312-4c31159f7f16.png)

<VPC가 없는 구조>

- VPC가 없다면 EC2 인스턴스들이 서로 거미둘처럼 연결되고 인터넷과 연결되어 복잡성이 증가
- 하나의 인스턴스만 초가되도 모든 인스턴스를 수정해야 하는 불편함이 생긴다.
- VPC를 적용하면 VPC별로 네트워크를 구성할 수 있고 각각의 VPC에 따라 다르게 네트워크 설정을 줄 수 있다.
- 각각 VPC는 완전히 독립된 네트워크처럼 작동하게 된다.

## VPC 구축

![https://user-images.githubusercontent.com/63579113/180641221-62b9eca4-7d18-4c9c-9ac2-f7ac46cdc8bb.png](https://user-images.githubusercontent.com/63579113/180641221-62b9eca4-7d18-4c9c-9ac2-f7ac46cdc8bb.png)

- VPC를 구축하기 위해서는 VPC의 아이피범위를 RFC1918이라는 사설 아이피 대역에 맞추어 구축해야 한다.
- VPC에서 사용하는 사설 아이피 대역
    
    ![https://user-images.githubusercontent.com/63579113/180640667-db218e3e-ba2a-49cf-be47-08937ecd7e90.png](https://user-images.githubusercontent.com/63579113/180640667-db218e3e-ba2a-49cf-be47-08937ecd7e90.png)
    
- 한번 설정된 아이피대역은 수정할 수 없다.
- 각각의 VPC는 완전히 독립적이다.

## subnet

- VPC는 서브넷을 잘개 쪼개는 과정
- 서브넷은 VPC안에 있는 VPC보다 더 작은 단위이기 때문에 아이피 범위가 더 작은 값을 갖는다.
- 서브넷을 나누는 이유는 더 많은 네트워크망을 만들기 위해서이다.
- 서브넷안에 RDS, EC2와 같은 리소스들을 위치시킬 수 있다.

## 라우팅과 테이블

- 네트워크 요청이 발생하면 데이터는 우선 라우터로 향한다.
- 라우터란 목적지이고 라우팅테이블은 각 목적지에 대한 이정표이다.
- 데이터가 라우터로 향하게 도면 요청은 각각 정의된 라우팅테이블에 따라 작동한다.
- VPC 외부로 향하는 트래픽은 처리할 수 없는데 이 떄는 인터넷 게이트웨이를 사용해야 한다.
- 인터넷과 연결되어 있는 서브넷을 퍼블릭 서브넷, 인터넷과 연결되어 있지 않는 서브넷을 프라이빗 서브넷이라고 한다.

## 인터넷 게이트웨이

- 퍼블릭 서브넷이라는 가정하에, -라우팅 데이블은 가장 먼저 목적지의 주소가 같은 VPC 내에 있는 지 확인 후 매칭되지 않으면 IGA(Internet Gateway)로 보낸다.
- VPC와 인터넷을 연결해주는 하나의 관문

## 네트워크 ACL과 보안그룹

- 방화벽과 같은 역할을 한다.
- 인바운드 트래픽과 아웃바운드 트래픽 보안정책을 설정할 수 있다.
- 네트워크 ACL과 보안그룹이 충돌한다면 보안그룹이 더 높은 우선순위를 갖는다.

## NAT 게이트웨이

![https://user-images.githubusercontent.com/63579113/180641226-25f5afc7-3bcc-424c-9547-fc39f682faa2.png](https://user-images.githubusercontent.com/63579113/180641226-25f5afc7-3bcc-424c-9547-fc39f682faa2.png)

- 프라이빗 서브넷이 인터넷과 통신하기 위한 아웃바운드 인스턴스이다.
- 퍼블릭 서브넷상에서 동작하는 NAT 게이트웨이는 프라이빗서브넷에서 외부로 요청하는 아웃바운드 트래픽을 받아 인터넷 게이트 웨이와 연결한다.

**참고**

[[[AWS] 가장쉽게 VPC 개념잡기](https://medium.com/harrythegreat/aws-%EA%B0%80%EC%9E%A5%EC%89%BD%EA%B2%8C-vpc-%EA%B0%9C%EB%85%90%EC%9E%A1%EA%B8%B0-71eef95a7098)](https://medium.com/harrythegreat/aws-%EA%B0%80%EC%9E%A5%EC%89%BD%EA%B2%8C-vpc-%EA%B0%9C%EB%85%90%EC%9E%A1%EA%B8%B0-71eef95a7098)