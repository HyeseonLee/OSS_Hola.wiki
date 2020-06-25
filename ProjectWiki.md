## 1. 멤버 소개
  1. 이혜선 (소프트웨어학부 2019077183) - Project Manager

    [Back-end]
     - A-jax를 이용하여 영상 별, 유저 별, 좋아요 기능 구현( 좋아요, 좋아요 취소 )
     - 카테고리(#태그)에 맞게 영상을 sorting하여 출력하는 기능 구현
     - 조코딩님의 AI 트레이닝 오픈소스 수정 

    [DataBase]
     - 유튜브 카테고리 별 영상 데이터 수집(영상 별 고유 key 사용)
     - 관계형 데이터 베이스인, sqlite3을 사용하여 기능 별 모델 생성(Video, Like, Category)
     
    [Front-end]
     - css적용 전, 전체적인 레이아웃 틀 점검 및 수정


  2. 노지영 (산업경영공학과 2018042660) 

    [Back-end]
     - 로그인/회원가입 기능 구현 
     - 영상 별, 유저 별, 댓글 기능 구현 (등록, 목록화)
     - 카카오의 RestAPI를 사용하여 음성 추출 ( 인공지능 트레이닝 시, 자세 판단 및 카운팅을 위한 음성 기술 )
  
    [DataBase]
     - 유튜브 카테고리 별 영상 데이터 수집( 영상 별 고유 key 사용)
     - 관계형 데이터 베이스인, sqlite3을 사용하여 기능 별 모델 생성 ( Comment, User, WorkingOutCategory )

    [Front-end]
     - 전체적인 최종 레이이웃 점검 및 수정


  3. 윤진난 (소프트웨어학부 2019044802)
    
    [Back-end]
     - 인공지능 동작 훈련
     - 카테고리 별 동영상 삽입

    [Database]
     - 유튜브 카테고리 별 영상 데이터 수집( 영상 별 고유 key 사용)

    [Front-end]
     - signup 페이지
     - 인공지능 detail 페이지 틀 구성
     - 인기동영상 detail 페이지 레이아웃 수정
     - 전체적인 레이아웃 보완 


  4. 고유미 (산업경영공학과 2018042533)

    [Back-end]
     - 인공지능 동작 훈련
     - 카테고리별 동영상 삽입

    [DataBase]
     - 유튜브 카테고리 별 영상 데이터 수집(영상 별 고유 key 사용)

    [Front-end]
     - 웹페이지 base 틀 구성
     - home 페이지 틀 구성
     - 인공지능으로 운동하기 home 페이지 틀 구성

    [문서화]


  5. 유지건 (산업경영공학과 2017061044)

    [Back-end]
     - 인공지능 동작 훈련

    [DataBase]
     - 유튜브 카테고리 별 영상 데이터 수집(영상 별 고유 key 사용)

    [Front-end]
     - login 페이지 
     - 인기동영상 detail 페이지 

    [문서화]


## 2. 프로젝트 홈페이지
### main home
![image](https://user-images.githubusercontent.com/51046701/85747143-fd617000-b741-11ea-9fd1-432ef4b7cee9.png)
### 인공지능 트레이닝 home
![image](https://user-images.githubusercontent.com/51046701/85747488-4a454680-b742-11ea-94c7-7c6dbe17f24e.png)
### 인기동영상 home (#하체)
<img width="1792" alt="KakaoTalk_20200626_002807024" src="https://user-images.githubusercontent.com/62432967/85749732-0fdca900-b744-11ea-9c3f-62112abc62f2.png">

### 인기동영상 home (#상체)

<img width="1792" alt="KakaoTalk_20200626_002807024_01" src="https://user-images.githubusercontent.com/62432967/85749743-11a66c80-b744-11ea-97ff-8d4a38006ffd.png">

### 인기동영상 detail

![image](https://user-images.githubusercontent.com/51046701/85747748-837db680-b742-11ea-9047-d8c919934de3.png)

### 인기동영상 detail _ 댓글 기능 구현

![image](https://user-images.githubusercontent.com/51046701/85756810-18d07900-b74a-11ea-8a65-20784b8fd7c4.png)

### 인공지능 트레이닝 detail

![인공지능 디테일 최종](https://user-images.githubusercontent.com/62432967/85749041-77debf80-b743-11ea-80e1-2b55411bea24.jpg)

### sign up

![image](https://user-images.githubusercontent.com/51046701/85747875-9e502b00-b742-11ea-8b02-fc035a8c0a1e.png)

### sign in

![image](https://user-images.githubusercontent.com/51046701/85748175-d5264100-b742-11ea-8cee-1d7f595a6e9d.png)




## 3. 프로젝트 소개


####  1. 프로젝트 타겟,목적, 방법


    a. target : 운동을 시작한지 얼마 안 되어 자세 교정 및 운동 추천이 필요한 사람들 및 집에서 홈트로 운동하는 사람들
    b. purpose :
      1. 영상과 함께 인공지능을 도입해 이용자의 자세를 교정한다.
      2. 운동에 대한 흥미 유발을 통해 지속 가능성을 높인다.
      3. 태그별로 부위별 운동을 보며 원하는 부위의 운동을 할 수 있다.
      4. 유투브를 들어가서 홈트를 하면 다른 영상을 보는 유혹에 빠질 수 있는데, 운동 전문 페이지를 구축하여 운동에 집중을 높인다.
      5. 운동하는 사람들의 댓글을 보며 동기부여를 유도한다.
    c. method :
      1. 이용자가 카메라를 설정해 본인의 자세와 영상의 자세를 비교한다.
      2. 인공지능을 학습시켜 자세가 어긋나면 알람이 울리도록 한다. 

####  2. 구성, 기능


    a. 검색창 : 검색을 통해 이용자 기반의 영상 목록을 보인다.
    b. 해쉬태그(#) : 해쉬태그 선택 시 해당 유형과 부위별 영상을 보인다.
    c. 회원가입 : 계정을 생성하여 영상 출력을 개인화한다.
    d. 로그인 : 계정에 접속한다.
    e. 탭(tap) :
      1. Home : 인공지능으로 운동 배우기, 인기동영상을 보이며 영상 시청을 유도한다.
      2. 인공지능 트레이닝 : 인공지능이 카메라에 담기는 이용자의 자세를 교정한다.
      3. 인기동영상 : 다른 이용자들이 많이 좋아요한 영상들을 랜덤으로 출력하여 영상 시청을 유도한다.

#### 3. 인공지능

[teachable machine](https://teachablemachine.withgoogle.com/)

    a. 런지, 스쿼트, 푸시업 등의 운동 자세를 학습
    b. fitme에 데이터 입력
    c. 카메라를 통해 이용자의 운동을 count
    d. 이용자의 자세가 잘못 될 경우 음성을 통해 알린다.
    e. 유의점 : 수축자세, 이완자세, 잘못된 자세 등 학습 시 머리, 팔, 다리 등이 인식에서 벗어나지 않게 한다.

####  4. 프로젝트 Repository

![레포입니다](https://user-images.githubusercontent.com/62432967/85753473-3f40e500-b747-11ea-851d-71e7235a649c.jpg)

####  5. 프로젝트 사용 언어
    a. Python 
    b. HTML
    c. CSS
    d. JS
    e. Jquery
    f. Json


## 4. 협업

####  1. [github](https://github.com/) 개발 Process
![프로젝트](https://user-images.githubusercontent.com/62432967/85709208-00e3ff80-b720-11ea-9295-7428570ec0a7.JPG)

    a. 제안할 작업이 생기면, Project To do에 카드 생성
    b. issue로 생성하고 싶은 부분은 convert to issue
    c. 해당 작업을 진행할 담당자가 정해지면 assign
    d. 생성된 issue는 Project에 Doing으로 이동
    e. 개발자는 issue/<이슈 번호> 네이밍을 가진 branch를 master에서 checkout. (ex. issue번호가 9번이라면, issue/9 )
    f. 작업이 완료되면 master branch로 pull request를 올린 이후 reviewer 기능을 통해 동료 개발자에게 리뷰를 요청하고, Project를 선택 (pull request가 Review Requested에 위치 할 것)
    g. review가 approve되면 merge하고, 문제 없이 작업이 완료되면 issue를 close하고 작업 branch를 제거. (pull request는 Reviewed로, issue는 Done으로 이동할 것)

####  2. 이슈 태그

    a. enhancement : new feature or request
    b. frontend : ui/ux
    c. feature : new feature
    d. bug : something isn’t working

####  3. Git commit message rule

    a. [Front-end] [Back-end] [Etc] 와 같은 접두어 붙이기
    b. docs: 문서를 수정하는 경우(회의록, TIL, READme.md 등)
    c. feat: 새로운 기능을 추가할 경우
    d. fix: 버그를 고친 경우
    e. style: 코드 포맷 변경, 세미콜론 누락, 스타일적인 부분에서의 수정
      ex ) [Front-end] feat: Add mainpage search box css
       중앙정렬을 위해 검색 div의 사이즈를 줄였습니다.

####  4. Issue를 통한 작업 할당 및 Issue 기반 Brannch 생성

    a. Issue를 통해 프로젝트에서 발생하는 모든 문제 관리
    b. 각 이슈에 tag/label 부여 (생성된 이슈에 대해 labeling을 통해 주제 구분)
    c. 해당 Issue에 대해 Assignees(책임자) 부여

####  5. 기능별 이슈 구분
-----------------------

- issue/1 : suggest git commit message rule
- issue/2 : plan/page layout #enhancement
- issue/3 : plan/feature design #enhancement
- issue/4 : feature/video model
- issue/5 : 개발 프로세스 정립
- issue/6 : 서비스에 관한 의견 공유
- issue/13 : feature/like user #feature
- issue/14 : feature/signup login #feature
- issue/16 : base page layout #frontend
- issue/17 : main home page #frontend
- issue/18 : login page #frontend
- issue/19 : sign up page #frontend
- issue/20 : main-AI-base-workout page #frontend
- issue/21 : AI-base-workout detail page #frontend
- issue/22 : main pop-video page #frontend
- issue/23 : pop-video detail page #frontend
- issue/25 : fitme data 수집 #enhancement
- issue/33 : bug/signup 오작동 #bug
- issue/34 : bug/login 오작동 #bug
- issue/41 : feature/customized user model #feature
- issue/42 : bug/좋아요 버튼 누르면 계속 로그인 창으로만 연결됨 #bug
- issue/47 : connecting front-end & back-end #enhancement
- issue/48 : feature/video tagging #feature
- issue/53 : feature/comment model #feature
- issue/58 : signup page/function #frontend
- issue/59 : mypage layout
- issue/67 : design/main AI home #frontend
- issue/72 : data upload #enhancement
- issue/77 : feature/create comment #feature
- issue/81 : model-training

----------------


####  6. Pull Request
![풀리퀘1](https://user-images.githubusercontent.com/62432967/85680788-958d3400-b705-11ea-8830-acdd8ec2cbd1.JPG)
![풀리퀘2](https://user-images.githubusercontent.com/62432967/85680780-945c0700-b705-11ea-8a15-dce9db9dd092.JPG)
![풀리퀘3](https://user-images.githubusercontent.com/62432967/85680787-958d3400-b705-11ea-9e5c-72337b111f15.JPG)

    a. 소스코드에 대한 질문 등 comment를 남기는 방식으로 pull request 진행 
    b. comment가 해결되면 Merge pull request로 해당 pull request 반영 


####  7. [slack](https://slack.com/intl/en-kr/)

    a. github과 slack 연동
    b. github repo에서 commit, push 등 이벤트 발생시 slack으로 notification 알림
    c. 프로젝트 진행상황 보고 및 팀원 내 소통

## 5. 개발 설계 관련 문서

####  1. Django

    a. Django란?

      1) 웹 프로그램을 쉽고 빠르게 만들수 있도록 도움을 주는 웹 프레임워크
      2) 왜 프레임워크가 필요한가?
        : 웹사이트를 구축할 때, 비슷한 유형의 요소들이 항상 필요(ex. 회원가입, 로그인, 로그아웃같이 사용자 인증을 다루는 방법 or 관리자패널, 폼 파일 업로드 등)
        : 바로 사용할 수 있는 구성요소들을 갖춘 프레임 워크를 제작

    b. django 구동 방식

      1) URLs: 분리된 뷰 함수를 작성하는 것이 각각의 리소스를 유지보수하기 훨씬 쉽다. URL mapper는 요청 URL을 기준으로 HTTP 요청을 적절한 view로 보내주기 위해 사용된다.

      2) View: HTTP 요청을 수신하고 HTTP 응답을 반환하는 요청 처리 함수이다. View는 Model을 통해 요청을 충족시키는 데 필요한 데이터에 접근하며 탬플릿에게 응답의 서식 설정을 맡긴다.

      3) Models: application의 데이터 구조를 정의하고 데이터베이스의 기록을 관리(추가, 수정, 삭제)하고 query하는 방법을 제공하는 파이썬 객체이다.

      4) Templates: 파일의 구조나 레이아웃을 정의하고(예: HTML 페이지), 실제 내용을 보여주는 데 사용되는 플레이스홀더를 가진 텍스트 파일이다. view는 HTML 탬플릿을 이용하여 동적으로 HTML 페이지(.js, .html)를 만들고 model에서 가져온 데이터로 채운다. 탬플릿이 꼭 HTML 타입일 필요는 없다.

    c. 가상환경(Virtual environment, virtualenv)

      1) 프로젝트 기초 전부를 Python/Django와 분리 (웹사이트가 변경되도 개발 중인 것에 영향을 주지 않는다.)
      2) 가상환경 사용하기 : (myvenv라는 이름의 가상환경을 만들었다면) 콘솔의 프롬프트 앞 (myvenv) 접두어가 붙으면 virtualenv 시작

    d. 프로젝트 내 적용 : 가상환경을 키고 Django 실행 후 서버 구동하기
<img width="779" alt="KakaoTalk_20200625_073821296" src="https://user-images.githubusercontent.com/62607197/85635015-dc543d00-b6b7-11ea-8a9a-bdf5eee20932.png">


####  2. Teachable Machine

    a. 웹캠을 통해 컴퓨터로 이미지/영상 인식 후 머신러닝 모델을 훈련하는 머신러닝 서비스

    b.작동 방식

      1) 예제 수집

      2) 모델 훈련 : 제공 한 예제를 기반으로 모델을 학습

      3) 테스트 및 조정

      4) 모델 사용 
        - 프로젝트 내 적용 : 인공지능 서비스 4가지 동작(squat, lunge, flank, push-up) 모델 훈련
<img width="952" alt="KakaoTalk_20200625_074130125" src="https://user-images.githubusercontent.com/62607197/85635019-deb69700-b6b7-11ea-9275-8d90c1c905b5.png">
<img width="946" alt="KakaoTalk_20200625_074230109" src="https://user-images.githubusercontent.com/62607197/85635026-e1b18780-b6b7-11ea-8ebc-4efefc2ed47d.png">


## 6. 향후 프로젝트 개발 사항
      1) squat 모델 제외 런지, 푸쉬업, 플랭크 모델 훈련 후 적용 필요
      2) 검색기능구현
      3) 회원가입 시 관심운동 설문조사
      4) 관심운동 수집 후 추천영상 제공
      5) 마이페이지 기능 구현
