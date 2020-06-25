## 1. Team Members
Lee Hye-sun (Software Department 2019077183) - Project Manager

    [Back-end]
     - Using A-jax to implement image-by-user, user-by-good functions (OK, OK, Cancel)
     - Implementing the function of sorting and printing images according to category (#tags)
     - Modifying Jocoding's AI training open source

    [DataBase]
     - Collect video data by YouTube category (use unique keys by video)
     - Create functional models using relational data base, sqlite3 (Video, Like, Category)

    [Front-end]
     - Check and correct the overall layout frame before applying css


Noh Ji-young (Industrial Management Engineering Department 2018042660)

    [Back-end]
     - Implementing login/member sign-up function
     - By image, user, and comment function (registration, listing)
     - voice extraction using Kakao's RestAPI (voice technology for posture determination and counting during artificial intelligence training)

    [DataBase]
     - Collect video data by YouTube category (use unique keys by video)
     - Create functional models using sqlite3, a relational database (Comment, User, WorkingOutCategory )

    [Front-end]
     - Check and correct the overall final layover


Yoon Jin-nan (Software Department 2019044802)

    [Back-end]
     - AI motion training
     - Insert video by category

    [Database]
     - Collect video data by YouTube category (use unique keys by video)

    [Front-end]
     - Signup Page
     - AI detail page frame configuration
     - Modifying the layout of popular video details pages
     - Complement overall layout


Ko Yu-mi (Industrial Management Engineering Department 2018042533)

    [Back-end]
     - AI motion training
     - Insert video by category

    [DataBase]
     - Collect video data by YouTube category (use unique keys by video)

    [Front-end]
     - Web Page Base Frame Configuration
     - Home Page Frame Configuration
     - Working out with artificial intelligence home page frame composition

    [Documentation]


Yoo Ji-gun (Industrial Management Engineering, 2017061044)

    [Back-end]
     - AI motion training

    [DataBase]
     - Collect video data by YouTube category (use unique keys by video)

    [Front-end]
     - Login Page
     - Popular video detail page

    [Documentation]

## 2. Project Home Page
### main home
![image](https://user-images.githubusercontent.com/51046701/85747143-fd617000-b741-11ea-9fd1-432ef4b7cee9.png)
### AI training home
![image](https://user-images.githubusercontent.com/51046701/85747488-4a454680-b742-11ea-94c7-7c6dbe17f24e.png)
### popular video home (#하체)
<img width="1792" alt="KakaoTalk_20200626_002807024" src="https://user-images.githubusercontent.com/62432967/85749732-0fdca900-b744-11ea-9c3f-62112abc62f2.png">

### popular video home (#상체)

<img width="1792" alt="KakaoTalk_20200626_002807024_01" src="https://user-images.githubusercontent.com/62432967/85749743-11a66c80-b744-11ea-97ff-8d4a38006ffd.png">

### popular video detail

![image](https://user-images.githubusercontent.com/51046701/85747748-837db680-b742-11ea-9047-d8c919934de3.png)

### popular video detail_Implementing comment function
![image](https://user-images.githubusercontent.com/51046701/85756810-18d07900-b74a-11ea-8a65-20784b8fd7c4.png)

### AI training detail

![인공지능 디테일 최종](https://user-images.githubusercontent.com/62432967/85749041-77debf80-b743-11ea-80e1-2b55411bea24.jpg)

### sign up

![image](https://user-images.githubusercontent.com/51046701/85747875-9e502b00-b742-11ea-8b02-fc035a8c0a1e.png)

### sign in

![image](https://user-images.githubusercontent.com/51046701/85748175-d5264100-b742-11ea-8cee-1d7f595a6e9d.png)




## 3. Introduce our Project


####  1. Project Target, Purpose, Method


    a. target : People who just started exercising and need posture correction and exercise recommendations
    b. purpose :
      1.  Introduce artificial intelligence with images to correct the user's posture.
      2. Promote sustainability by inducing interest in exercise.
      3. You can do the exercise you want by looking at the exercise by tag.
      4. Entering YouTube and home-treating can tempt you to watch other videos, and build a page specializing in exercise to increase your focus on exercise.
      5. Encourage motivation by reading comments from people who work out.
    c. method :
      1. The user sets up the camera to compare his or her posture with that of the video.
      2. Learn artificial intelligence so that the alarm goes off when the posture is off. 


####  2. composition, function


    a. Search Bar : Show user-based video list through search.
    b. Hashtag(#): When the hashtag is selected, the video of the type and part is displayed.
    c. Sign-up : Create an account to personalize the video output.
    d. Login: Access the account.
    e. Tap :
      1. Home: Learning exercise with artificial intelligence, showing popular video clips and inducing video viewing.
      2. AI training: Corrects the posture of the user on the camera.
      3. Popular videos: Other users are very good. Randomly print out one image to induce viewing.

#### 3. Artificial Intelligence

[teachable machine](https://teachablemachine.withgoogle.com/)

    a. Learning exercise positions such as lunges, squats, push-ups, etc.
    b. Entering data in FITME page.
    c. Count the user's exercise through the camera.
    d. If the user's posture is incorrect, the user is notified by voice.
    e. Significance: Keep the head, arms, and legs from being recognized when learning, such as constrictive posture, relaxation posture, and incorrect posture.

####  4. Project Repository

![레포입니다](https://user-images.githubusercontent.com/62432967/85753473-3f40e500-b747-11ea-851d-71e7235a649c.jpg)

#### 5. project language
    a. Python
    b. HTML
    c. CSS
    d. JS
    e. Jquery
    f. Json


## 4. Collaboration

####  1. [github](https://github.com/) Development Process
![프로젝트](https://user-images.githubusercontent.com/62432967/85709208-00e3ff80-b720-11ea-9295-7428570ec0a7.JPG)

    a. Generate a card in Project To do when a suggestion is made.
    b. The part that you want to create as an issue is convert to issue.
    c. Assign once the person in charge of the work is determined.
    d. The generated issue is moved to 'Doing' on the project.
    e. Developers check out the branch with the name issue/<issue number> from the master. (If the number is 9, issue/9)
    f. When the task is completed, post a pull request to the master branch and request a review from a fellow developer through the reviewer function and select a project. (Pull request will be located in Review Requested)
    g. When the review is applied, perform a Merge. When the work is completed without any problems, close the issue and remove the work branch. (Pull request moved to Reviewed and issue to 'Done'.)

####  2. Tagging Issue

    a. enhancement : new feature or request
    b. frontend : ui/ux
    c. feature : new feature
    d. bug : something isn’t working

####  3. Git commit message rule

    a. Prefix to commit message (ex.[Front-end] [Back-end] [Etc])
    b. docs: Modifying documents (meeting minutes, TIL, READme.md, etc.)
    c. feat: When adding new features
    d. fix: fix the bug
    e.  change code format, miss semicolon, modify in style
      ex ) [Front-end] Feat: Add mainpage search box css
      Size of search div has been reduced for central alignment.

####  4. Job assignments through Issue and creation of an Issue-based Branch

    a. Managing all issues in a project through Issue
    b. Give tag/label to each issue (labeling the created issue)
    c. Assignees for corresponding Issue

####  5. Identifying issues by function
-----------------------

- issue/1 : suggest git commit message rule
- issue/2 : plan/page layout _#enhancement_
- issue/3 : plan/feature design _#enhancement_
- issue/4 : feature/video model
- issue/5 : 개발 프로세스 정립
- issue/6 : 서비스에 관한 의견 공유
- issue/13 : feature/like user _#feature_
- issue/14 : feature/signup login _#feature_
- issue/16 : base page layout _#frontend_
- issue/17 : main home page _#frontend_
- issue/18 : login page _#frontend_
- issue/19 : sign up page _#frontend_
- issue/20 : main-AI-base-workout page _#frontend_
- issue/21 : AI-base-workout detail page _#frontend_
- issue/22 : main pop-video page _#frontend_
- issue/23 : pop-video detail page _#frontend_
- issue/25 : fitme data 수집 _#enhancement_
- issue/33 : bug/signup 오작동 _#bug_
- issue/34 : bug/login 오작동 _#bug_
- issue/41 : feature/customized user model _#feature_
- issue/42 : bug/좋아요 버튼 누르면 계속 로그인 창으로만 연결됨 _#bug_
- issue/47 : connecting front-end & back-end _#enhancement_
- issue/48 : feature/video tagging _#feature_
- issue/53 : feature/comment model _#feature_
- issue/58 : signup page/function _#frontend_
- issue/59 : mypage layout
- issue/67 : design/main AI home _#frontend_
- issue/72 : data upload _#enhancement_
- issue/77 : feature/create _comment #feature_
- issue/81 : model-training

----------------


####  6. Pull Request
![풀리퀘1](https://user-images.githubusercontent.com/62432967/85680788-958d3400-b705-11ea-8830-acdd8ec2cbd1.JPG)
![풀리퀘2](https://user-images.githubusercontent.com/62432967/85680780-945c0700-b705-11ea-8a15-dce9db9dd092.JPG)
![풀리퀘3](https://user-images.githubusercontent.com/62432967/85680787-958d3400-b705-11ea-9e5c-72337b111f15.JPG)

    a. Pull request by leaving comments, such as questions about source code.
    b. Merge pull request to reflect the pull request once the comment is resolved.


####  7. [slack](https://slack.com/intl/en-kr/)

    a. github and slack interlock.
    b. Notify by slack when events such as commit, push, etc. occur in github repo.
    c. Reporting the progress of the project and communicating within the team.

## 5. Development Design Related Program


####  1. Django

    a. What is Django?

      1) Web framework that helps you create web programs quickly and easily
      2) Why is a framework necessary?
        : Similar types of elements are always required when building a website (ex. How to handle user authentication, such as membership, login, and logout, or administrator panel, upload form files, etc.)
        : Create framework with ready-to-use components

    b. How does Djnago work?

      1) URLs: Creating a separate view function is much easier to maintain each resource. The URL mapper is used to send HTTP requests to the appropriate view based on the request URL.

      2) View: A request processing function that receives HTTP requests and returns HTTP responses. View uses the Model to access the data needed to meet the request and entrusts the template with formatting the response.

      3) Models: A Python object that defines the data structure of an application and provides a way to manage (add, modify, delete) and query the records of a database.

      4) Templates: A text file that defines the structure or layout of a file (e.g., HTML pages), and has a placeholder used to show actual content. The view dynamically creates HTML pages (.js, .html) using HTML templates and populates them with data from models. The template does not necessarily have to be HTML type.

    c. Virtual environment (virtualenv)

      1) Detach the entire foundation of the project from Python/Django (The website changes do not affect what is being developed.)
      2) Using Virtual Environments: (If you have created a virtual environment named myvenv) Start virtualenv when the (myvenv) prefix is attached to the prompt on the console.

    d. Application in project: Turn on virtual environment and run server after running Django
<img width="779" alt="KakaoTalk_20200625_073821296" src="https://user-images.githubusercontent.com/62607197/85635015-dc543d00-b6b7-11ea-8a9a-bdf5eee20932.png">


####  2. Teachable Machine

    a. Machine learning service to train machine learning models after image/video recognition by computer through webcam

    b. How does Teachable Machine work?

      1) Collecting examples

      2) Model training: Learning a model based on the example provided

      3) Testing and adjusting

      4) Using the model
        - Application within the project: training on four movements (squat, lunge, plank, push-up) of artificial intelligence services
<img width="952" alt="KakaoTalk_20200625_074130125" src="https://user-images.githubusercontent.com/62607197/85635019-deb69700-b6b7-11ea-9275-8d90c1c905b5.png">
<img width="946" alt="KakaoTalk_20200625_074230109" src="https://user-images.githubusercontent.com/62607197/85635026-e1b18780-b6b7-11ea-8ebc-4efefc2ed47d.png">


## 6. Project develop list
      1) Application is required after training for lunges, push-ups, and plank models excluding squat models.
      2) Implementing search functions
      3) Survey on the movement of interest when signing up as a member
      4) Recommended videos are provided after collecting the movement of interest.
      5) Implementing My Page function