## 1. Team Members
  1. Lee Hyeseon
  2. Roh Jiyoung
  3. Yun Jinnan
  4. Koh Yumi
  5. Yu Jigun

## 2. Project Home Page
  (# url)
<img width="945" alt="KakaoTalk_20200625_073558198" src="https://user-images.githubusercontent.com/62607197/85634990-cf374e00-b6b7-11ea-806e-06b5c1513ccd.png">

## 3. Introduce our Project


####  1. Project Target, Purpose, Method


    a. target : People who just started exercising and need posture correction and exercise recommendations
    b. purpose :
      1.  Introduce artificial intelligence with images to correct the user's posture.
      2. Promote sustainability by inducing interest in exercise.
    c. method :
      1. The user sets up the camera to compare his or her posture with that of the video.
      2. Learn artificial intelligence so that the alarm goes off when the posture is off. 
      3. Survey the exercise of interest in sign-up and recommend the exercise based on interest.

####  2. composition, function


    a. Search Bar : Show user-based video list through search.
    b. Hashtag(#): When the hashtag is selected, the video of the type and part is displayed.
    c. Sign-up : Create an account to personalize the video output.
    d. Login: Access the account.
    e. Tap :
      1. Home: Learning exercise with artificial intelligence, showing popular video clips and inducing video viewing.
      2. Learning Exercise with Artificial Intelligence: Corrects the posture of the user on the camera.
      3. Popular videos: Other users are very good. Randomly print out one image to induce viewing.

#### 3. Artificial Intelligence

[teachable machine](https://teachablemachine.withgoogle.com/)

    a. Learning exercise positions such as lunges, squats, push-ups, etc.
    b. Entering data in FITME page
    c. Count the user's exercise through the camera
    d. If the user's posture is incorrect, the user is notified by voice.
    e. Significance: Keep the head, arms, and legs from being recognized when learning, such as constrictive posture, relaxation posture, and incorrect posture.

####  4. Project Repository

    a. (# 프로젝트 마무리 후 폴더의 구조를 그리고, 간단한 설명)


## 4. Collaboration

####  1. [github](https://github.com/) Development Process
![프로젝트](https://user-images.githubusercontent.com/62432967/85709208-00e3ff80-b720-11ea-9295-7428570ec0a7.JPG)

    a.  제안할 작업이 생기면, Project To do에 카드 생성
    b. issue로 생성하고 싶은 부분은 convert to issue
    c. 해당 작업을 진행할 담당자가 정해지면 assign
    d. 생성된 issue는 Project에 Doing으로 이동
    e. 개발자는 issue/<이슈 번호> 네이밍을 가진 branch를 master에서 checkout. (ex. issue번호가 9번이라면, issue/9 )
    f. 작업이 완료되면 master branch로 pull request를 올린 이후 reviewer 기능을 통해 동료 개발자에게 리뷰를 요청하고, Project를 선택. (pull request가 Review Requested에 위치 할 것.)
    g. review가 approve되면 merge하고, 문제 없이 작업이 완료되면 issue를 close하고 작업 branch를 제거. (pull request는 Reviewed로, issue는 Done으로 이동할 것.)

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
    c. 소스코드가 merge되면 자동으로 해당 issue는 close 처리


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