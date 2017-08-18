## 1. 주제.
Spring 프레임워크의 ComponantScan과 RequestMapping을 재현하여 제작한 simple 프레임워크와 카카오톡의 자동응답 API를 이용하여 다음과 같이 규칙기반AI 질의응답시스템 개발<br>
![](https://raw.githubusercontent.com/NAMWONGU/Hanyang-Graduation-Project/master/image/a1.png)
![](https://raw.githubusercontent.com/NAMWONGU/Hanyang-Graduation-Project/master/image/a2.png)
## 2. 도전 과제.
### 1. Simple 프레임워크 구현
### 2. 카카오톡 자동응답 API를 이용한 사용자가 쉽게 접근할 수 있는 Q&A 인터페이스 구축
### 3. 약 7세정도 수준의 꼬마 남자를 모델로 하여 다양한 질문이나 대화를 걸면 그에 맞는 반응을 하는 AI 제작.
## 3. 세부 내용.
### 1. Simple 프레임워크 – 기존 설명과 마찬가지로 ComponantScan과 RequestMapping 기능이 존재하여 annotaion만으로도 간단하게 의존성주입과 각각의 Request를 처리 할 수 있는 프레임워크 제작.
### 2. 카카오톡 자동응답 API이용 – 질의응답 시스템을 실제로 많은 사용자가 이용하게 하려면 누구나 쉽게 접할 수 있는 매체를 통해 제공해줘야 하는데 그 방법으로써 카카오톡의 플러스 친구라는 자동응답 API를 선택.
![](https://raw.githubusercontent.com/NAMWONGU/Hanyang-Graduation-Project/master/image/a3.png)
![](https://raw.githubusercontent.com/NAMWONGU/Hanyang-Graduation-Project/master/image/a4.png)
### 3. 규칙기반 질의응답 시스템 – 딥러닝으로 처리하기 위해선 방대한 대화형 자료가 필요. 그러나 이러한 방대한 대화형 자료를 구하기가 힘들뿐더러, 질의응답이라는 특정한 분야의 좁은 영역에서는 오히려 신뢰도가 떨어질 수가 있다. 그리하여 한정된 영역이라면 그 분야에 대한 전문성 있는 지식만 존재한다면 높은 신뢰도의 정보를 사용자에게 제공할 수 있는 규칙기반 AI를 이용하여 시스템을 구현한다.
> 사용한 예정 개발툴 : ChatScript
> - Chatscript는 자연어 처리 및 대화 관리를 위한 인공지능(Artificial Intelligence) 개발툴
> - 일본 SpeakGlobal사의 영어를 가르치는 교사 Ben(=ESL 챗봇)과 미국 아마존의 자연어 검색서비스 그리고 세계 최대의 기업정보>  서비스 회사인 미국 Dun & BradStreet의 자연어 검색에도 사용되어 상업적으로도 그 성능을 입증 받고 있는 개발툴
## 4. 전체 구조
![](https://raw.githubusercontent.com/NAMWONGU/Hanyang-Graduation-Project/master/image/a5.png)