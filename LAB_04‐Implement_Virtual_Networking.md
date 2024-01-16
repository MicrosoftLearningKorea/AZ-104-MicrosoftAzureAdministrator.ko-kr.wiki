# [랩 04 - 가상 네트워킹 구현](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator.ko-kr/blob/main/Instructions/Labs/LAB_04-Implement_Virtual_Networking.md)

# 지시사항
* 기존 리소스 그룹이 없다면 적당한 이름 지정

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/47f92a1d-c45d-421e-b96a-1f2fa1e9fa50)


# 연습 1 – 작업 1 - 4번
* IP주소 공간 설정이 랩화면과 다를수 있음. 아래 화면 참고할 것.

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/4597d575-9c7b-413a-8b1e-ec145f5d27ee)

# 연습 1 – 작업 2 - 4번
* 기본 비밀번호를 그냥 사용.
* 굳이 비번을 변경하고자 할 때, 파일을 편집할때, CloudShell에서 Code . 실행

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/e19c8e77-6d72-4ce9-b137-39998536da68)


# 연습 1 – 작업 2 - 5번
* VM크기를 사용할 수 없다는 오류가 나는 경우 아래 확인을 해서 가능한 VM크기로 설정한다.
~~~
az group show -n az104-04-rg1 --query location
az vm list-skus --location eastus -o table --query "[? contains(name,'Standard_D2s')].name"
~~~


# 연습 1 – 작업 3 - 1번
* 만약 공용IP “새로만들기” 버튼이 없다면,,
* 메뉴얼하게 공용IP를 생성후에 선택해준다.
* 검색 > “공용 IP”를 선택해서 해당 이름으로 미리 생성
~~~
az104-04-pip0
az104-04-pip1
~~~

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/a0ab2235-b2ae-4692-8154-9561f344f474)

# 연습 1 – 작업 3 - 15번
* 2번을 클릭해서 새로 공용IP생성시에,, 
* 아래와 1번과 같은 오류가 발생시에,
* 공용IP선택시 DNS관련 오류시   
![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/eb413608-8b58-4d0c-b9ec-b5345e5c859c)

* 아래 그림처럼 az104-04-pip0 에서 상단에 "연결"메뉴로 연결을 해본다.   
![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/10005e1b-5890-48f8-8e45-7fb21e38bb91)


* 또는 CloudShell에서 다음 명령으로 수동으로 설정한다.   
~~~
az network nic ip-config update --name ipconfig1 --nic-name az104-04-nic0 --resource-group az104-04-rg1 --public-ip-address az104-04-pip0

az network nic ip-config update --name ipconfig1 --nic-name az104-04-nic1 --resource-group az104-04-rg1 --public-ip-address az104-04-pip1
~~~



# 연습 1 – 작업 4 - 10
* 번역이 약간 틀림. 아래 그림 참조.

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/c81ff0f5-4f17-4e8e-acaf-73f1bbc99513)





