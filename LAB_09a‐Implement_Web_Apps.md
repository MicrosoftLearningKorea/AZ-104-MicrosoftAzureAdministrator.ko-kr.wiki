# [랩 09a - 웹앱 구현](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator.ko-kr/blob/main/Instructions/Labs/LAB_09a-Implement_Web_Apps.md)

# 지시사항 - 5
* 클라우드셀을 생성할 때,
* “미국 동부＂로 지정하기
* 기존에 있는 리소스그룹중에 첫번째에다가 만들 것.

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/af0d7b57-f49b-4fc1-83c2-05a5f0d052a3)




# 연습 1 – 작업 1 - 3번
* 기존 첫번째 리소스그룹에 생성
* 웹앱이름은 전역으로 고유한 적당한 이름

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/1dd3721e-15a4-44e6-addd-2586e03ee36a)


# 연습 1 – 작업 3 - 1번
* PRODUCTION 스테이지가 아니라 staging 스테이지 에서임.

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/e01def88-247e-4d85-9cf7-157861945022)

# 연습 1 – 작업 3 - 4번
* 사용자 계정은 유니크해야 함.
* 명령줄로 배포 계정 생성도 가능함.
> az webapp deployment user set –user-name hahaysh20230112 –password P@ssw0rd


![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/dd813fc6-0105-40f2-8654-31c5dbec8bb6)

# 연습 1 – 작업 4 - 5번,  6번
> git remote add [deployment_user_name] [git_clone_url]

> git push [deployment_user_name] master

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/8590b15e-579e-4b86-8218-0c1df5bc9aae)


# 연습 1 – 작업 5 - 2번,3번,4번

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/15063a64-95cf-4379-9993-cf6b0ffcb222)

# 연습 1 – 작업 6 - 1번
* 스케일 아웃(App Service 요금제) 메뉴 선택

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/78da892c-bf52-4dd3-b456-24ebcd70dfe6)

# 연습 1 – 작업 6 - 1번,2번,3번,4번
* “매트릭에 따라 스케일링“  “메트릭 기준 크기 조정＂

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/dde39ec4-7dd7-4129-bc7a-c87cfb2cfa38)

# 연습 1 – 작업 6 - 9번
* 리소스 그룹 명을 실제 이름을 수정할 것
> “az104-09a-rg1” --> “az104-09a-rg1-XXXXXX”

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/947ff9c4-590e-472a-a84c-6b06b00f0263)

# 연습 1 – 작업 6 - 11번,12번,13번
* 2증가하기까지 시간이 소요됨.
* (시간이 너무 걸리면 그냥 마무리…)

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/8a67cb21-5f62-4791-9da4-2dd9ef1f5a10)

















