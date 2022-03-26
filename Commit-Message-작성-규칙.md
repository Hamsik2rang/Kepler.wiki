# Commit Message 작성 규칙
## 1. 커밋 메시지 header는 작업 구분에 따라 다음과 같은 키워드를 꼭 붙입시다.
* **feat** : 새로운 기능을 구현한 경우
* **fix** : 버그를 고친 경우
* **refactor** : 리팩토링 작업을 한 경우
* **style** : 기능을 손보지 않고 변수명, 코딩 스타일 등의 가독성 향상 작업을 한 경우
* **docs** : 코드 작업이 아닌 기타 문서 작업을 한 경우(gitignore, README 등)
* **art** : 아트 작업물(모델링)의 추가, 수정, 삭제

> ex.  
> feat: vertex shader 작성  
> fix: 카메라가 이상하게 회전하는 버그 수정  
> style: Renderer 내부의 포인터 변수들에 p 구분자 추가  
> refactor: 오브젝트 회전 Euler-angle 대신 Quaternion을 이용하도록 개선  

## 2. 커밋 메시지의 Body에는 작업에 대한 세부 설명을 작성하며, 특정 Issue에 연관된 작업이라면 Issue Number(#N)을 명시합니다.
> ex.  
> Header-----   
> fix: 카메라가 이상하게 회전하는 버그 수정  
> Body-----  
> #7 작업 완료. 카메라 기저 이전을 하는 과정에서 world space의 y축을 기준으로 하지 않고   
> 카메라 기저의 y축을 이용하고 있어 이를 수정했습니다.  

--추후 작성--