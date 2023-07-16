# [랩 05 - 사이트 간 연결 구현](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator.ko-kr/blob/main/Instructions/Labs/LAB_05-Implement_Intersite_Connectivity.md)

# 지시사항 -5번
* 클라우들셀 생성할때, 지역을 “미국 동부＂로 지정한다.
* 리소스 그룹은 첫번째껄로 선택한다.(새로 생성하면 오류남)

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/b72947ed-5ac4-435b-98fe-33c03abc128c)



# 연습 1 – 작업 1 - 5번
* 스크립트 실행은 **메모장에 담아서 정리해서 실행할것.**
* 새로 만들지 말고, 기존에 있던 두번 째 리소스그룹을 선택 할 것.
* 아래 구문 참고

> $location1 = 'eastus'

> $location2 = 'westus'

> $rgName = 'az104-05-rg1-lod28725303’ <-- 기존 두번째 리소스그룹명사용

> New-AzResourceGroup -Name $rgName -Location $location1 <-- 실행 불필요

![image](https://github.com/MicrosoftLearningKorea/AZ-104-MicrosoftAzureAdministrator.ko-kr/assets/24690076/8d03fd12-e030-43ce-9309-c00bbbcbe640)


# 연습 1 – 작업 2 - 5번, 7번, 10번
* 피어링 설정을 포탈에서 설정하거나,
* 혹은, 피어링 설정에서 가상네트워크가 리스트업 안되는 경우에는 스크립트를 실행해서 구성한다.
* **(둘중에 하나만 하면 됨)**


