## AOP
공통 관심 사항, 핵심 관심 사항 분리하는것 (package level로 공통 관심사항을 빼서 관리한다.)

AOP 적용 전
![](https://github.com/lllilllilllilili/self-study/blob/master/Utils/Image/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202021-11-24%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%201.48.30.png)

AOP 적용 후 

중간에 proxy를 두어 여기서 먼저 처리하고 proceed()로 다음 비지니스 로직을 실행하게 된다. 

![](https://github.com/lllilllilllilili/self-study/blob/master/Utils/Image/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA%202021-11-24%20%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE%201.48.34.png)