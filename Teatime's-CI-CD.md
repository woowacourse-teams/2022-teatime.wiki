# 티타임의 CI/CD

## 🍵우리는 CI/CD 를 왜 쓰는 가?

티타임은 짧은 배포 주기를 가지고 있는 팀이다. 

- 짧은 배포 주기에서 CI/CD가 없는 수작업은 개발자의 생산성을 떨어뜨린다.
- 빌드, 테스트가 안돌아가는 코드를 배포하는 실수를 방지할 수 있다. (빠른 피드백과 복구.)
- 개발자의 리소스를 줄여줌으로서 개발자가 더 생산적인 일에 몰두할 수 있게 도와준다.
- 중복되고 반복되는 일을 줄여준다.
- 코드의 신뢰도를 높여준다.
- 무엇 보다 배포를 할 때

```java
1. 배포를 할 때마다 인스턴스에 접근해 git pull을 받고 build하고 jar를 실행한다.

2. 배포를 할 때마다 인스턴스에 접근해 shell script를 실행한다(./deploy.sh)

3. CI/ CD 도구를 이용해 위의 모든 것을 자동화 한다.
```

우리는 1, 2, 3 순서대로 배포를 진행해 왔다. 이를 돌이켜 생각해 보면 CI/CD의 필수 불가결함을 잘 느낄 수 있을 것이다. 

      

## 🍵우리의 CI/CD

## **Jenkins**

수 많은 CI/CD 도구 중 Jenkins를 사용하였다. 

### why?

- 커뮤니티가 활성화 되어 있어 처음 CI/CD를 도입하는 입장에서 레퍼런스가 많았다.
- CI/CD의 모든 기능을 무료로 사용할 수 있다.

### How to apply

1. CI/CD 전용 인스턴스에 docker를 설치하고 jenkins image를 container에 올린다. 
    - 도커 설치: [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)
    - 도커 권한 부여: `sudo chmod 006 /var/run/docker.sock`
2. jenkins 이미지 다운: `docker pull jenkins/jenkins:jdk11`
3. jenkins 컨테이너에 띄우기: `docker run -d --restart always -p 80:8080 -v /jenkins:/var/jenkins_home --name jenkins -u root jenkins`
4. 웹 콘솔 접속 후, 회원 가입하고 Jenkins 홈페이지 이동 
5. Credentials 세팅 
    - 파이프라인 상에서 push나 서브모듈 등 권한이 필요한 일이 있다면 credentials 필요
6. SSH 관련 플러그인 설치 
    - 상황에 따라 최신화된 안전한 플러그인을 설치해야 한다.
    - 현재는 `ssh agent` 사용
7. 파이프 라인 생성
8. pipeline syntax의 steps syntax를 통해 깃 레포지토리 및 credientials를 세팅 
9. script 작성

 

**백엔드** 

1. **github hook 감지** 
2. **test & build**
3. **ssh로 jar 파일 전송 후 쉡 스크립트 실행**

```java
pipeline {
    agent any
    stages {
        stage('clone') {
            steps {
                checkout([$class: 'GitSCM', 
                branches: [[name: '*/develop']], 
                extensions: 
                [[$class: 'SubmoduleOption', 
                    disableSubmodules: false, 
                    parentCredentials: true, 
                    recursiveSubmodules: false, 
                    reference: '', 
                    trackingSubmodules: true]], 
                userRemoteConfigs: 
                [[credentialsId: 'repo-and-hook-access-token-credentials', 
                    url: 'https://github.com/woowacourse-teams/2022-teatime']]
                    ]
                )
            }
        }
        stage('build') {
            steps {
                dir("./back") {
                    sh "./gradlew clean build"
                }
            }
        }
        stage('ssh') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: "key-teatime", keyFileVariable: 'my_private_key_file')]) {
                    sh "scp -o StrictHostKeyChecking=no -i ${my_private_key_file} back/build/libs/teatime-0.0.1-SNAPSHOT.jar ubuntu@192.168.2.93:/home/ubuntu"
                    sh "ssh -o StrictHostKeyChecking=no -i ${my_private_key_file} ubuntu@192.168.2.93 ./deploy.sh -e prod"  
                }
            }
        }  
    }
}
```

**프론트** 

```java
pipeline {
    agent any
    stages {
        stage('run') {
            steps {        
                sshagent (credentials: ['jenkins-ssh']) {
                sh """
                    ssh -o StrictHostKeyChecking=no ubuntu@192.168.2.26 "cd 2022-teatime && ./deploy.sh -e prod"
                """
                }
            }
        }
    }
}
```

1. github hook 감지
2. **ssh로 프로젝트 파일 전송 후 쉡 스크립트 실행**

## 🍵Trouble shooting

### 1. **Swap Memory**

**trouble.** 

성능이 낮은 t4.micro 인스턴스를 사용하고 있다. 성능의 문제로 jenkins가 실행되는 서버가 다운되는 상황이 발생했다. (cpu 사용량 증폭)

**solution.** 

swap memory를 설정해 주어 hhd의 자원을 사용해 cpu 사용량 증폭 문제 해결 

swap memory

```
RAM이 부족할 경우가 있으므로 HDD의 일정공간을 마치 RAM처럼 사용하는 것이다. 반 강제적으로 RAM을 증설한 듯한 효과를 볼 수 있다. 
```

1. sudo dd if=/dev/zero of=/swapfile bs=128M count=16
2. sudo chmod 600 /swapfile
3. sudo mkswap /swapfile
4. sudo swapon /swapfile
5. sudo swapon -s
6. sudo vi /etc/fstab
7. /swapfile swap swap defaults 0 0
8. free -h

### 2. **SSH Permission Denied**

**trouble**

jenkins 서버에서 Was 서버로 build된 산출물을 전송하려고 했는데 `Permission Denied(public key)`  에러가 발생 

**solution**

jenkins에서는 jenkins라는 계정을 사용하고 이 계정에는 pem키에 대한 접근 권한이 없기 때문에 발생한 에러이다. 

1. **플러그인 교체**
    1. ssh 관련 플러그인을 보다 최신화된 플로그인으로 교체 했다. 
        
        `publish over ssh → SSH Agent`
        
2. SSH 인증서 생성
    1. jenkins에서 SSH key를 직접 생성한다.
    
    ```bash
    $ cd /home/ubuntu
    # jenkins_home 경로에 .ssh 폴더 생성
    $ mkdir .ssh
    $ cd .ssh
    # ssh 인증서 생성
    $ ssh-keygen -t rsa -b 4086
    # yes(비밀키), yes.pub(공개키) 생성 
    ```
    
    b. jenkins에 ssh 인증 정보 등록 ( `비밀키`를 등록한다.)
    
    1. jenkins 관리 > Manage Credentials
    2. Stores scoped to Jenkins > global > Add Credntials 선택
    3. ssh 정보 입력

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/f898277d-55b3-4932-b710-1c9dfc122916/Untitled.png)

        c. 원격 서버에 `공개키`를 등록한다.

```bash
$ cd .ssh/
$ ls -al
total 12
drwx------ 2 ubuntu ubuntu 4096 Jul 28 06:27 .
drwxr-x--- 8 ubuntu ubuntu 4096 Jul 28 09:03 ..
-rw------- 1 ubuntu ubuntu  969 Jul 28 05:45 authorized_keys
$ vim authorized_keys
# authorized_keys 파일 안에 젠킨스 서버에서 생성한 공개키를 등록한다.
```

### 더 생각해 보기

1. **현재 front 코드의 CI 작업이 이루어 지지 않고 있다.** 
    - jenkins에서 CI 작업을 진행하려고 했으나 build된 dist 폴더 boot 후, 배포 서버가 최신화 되지 않는 문제가 있다.
2. **현재 front 코드가 변경되든지 back 코드가 변경되든지 이를 구분하지 않고 github hook이 발생하고 있다.** 
    
    → 브랜치 처리 전략을 다르게 해, 쓸데 없는 hook이 일어나는 상황을 방지해 보자. 
    
3. **테스트 자동화** 
    - 현재 많은 branch에서 develop으로(feat → deveop) push가 일어나고 있는 상황이다.
        
        이 때에 테스트 자동화 기술을 도입하면 팀의 생산성이 더 증가될 것이다. 
        
        **기능**
        
        - 깃허브 엑션  workflow 적용 (테스트 자동화)
            - 설정하기가 비교적 편하고 우리의 리소스가 아닌 깃허브가 제공하는 리소스를 사용한다는 장점이 있지만 그렇기 때문에 속도가 느리다는 단점이 존재한다.
        - 실패한 코드에 코멘트
        - 실패한 테스트 개수 보여주기
        
        **tool**
        
        - 소나 클라우드
        - 소나 큐브
        - jacoco

### **TIP**

- jenkins의 **블루오션 플러그인**을 사용해 봐라
- 지난 기수(2기, 3기)의 레포를 탐색해 보기
- **multi branch 파이프 라인** 도입
- **aws code deploy** 도입
- pipeline을 사용하면 원하는 시점에 원하는 명령을 할 수 있다.
    - 일반 job에 비해 관리면에서 편하다.
    - 요즘은 대부분 pipeline을 사용한다.
- 요즘에는 **github action**을 통해 간단하게 CI/CD를 한다.
    - 하지만 우테코에서는 고정된 인바운드 규칙? 때문에 github action으로 cI/cd를 못한다.

**참고**

[[[우젠구 1편] AWS EC2에 젠킨스 설치하기](https://velog.io/@sihyung92/%EC%9A%B0%EC%A0%A0%EA%B5%AC-1%ED%8E%B8-AWS-EC2%EC%97%90-%EC%A0%A0%ED%82%A8%EC%8A%A4-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0)](https://velog.io/@sihyung92/%EC%9A%B0%EC%A0%A0%EA%B5%AC-1%ED%8E%B8-AWS-EC2%EC%97%90-%EC%A0%A0%ED%82%A8%EC%8A%A4-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0)

[[[우젠구2편] 젠킨스 파이프라인을 활용한 배포 자동화](https://velog.io/@sihyung92/%EC%9A%B0%EC%A0%A0%EA%B5%AC2%ED%8E%B8-%EC%A0%A0%ED%82%A8%EC%8A%A4-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94)](https://velog.io/@sihyung92/%EC%9A%B0%EC%A0%A0%EA%B5%AC2%ED%8E%B8-%EC%A0%A0%ED%82%A8%EC%8A%A4-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8%EC%9D%84-%ED%99%9C%EC%9A%A9%ED%95%9C-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94)