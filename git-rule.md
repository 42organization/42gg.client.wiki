📌 **Git**

🔸**branch 이름 규칙**

+ Action/ 작업내용 #[이슈번호]

- > feat/ 로그인 기능구현 #5321

🔸**branch로 작업하기**

- Git checkout -b 브랜치이름 // 브랜치 만들기
- 작업하고…
- Git add
- commit
- Git push origin 브랜치이름

🔸**Commit message**

+ [Action] 어떻게 보다는 무엇과 왜로 설명 #[이슈번호]

- > [Feat] 로그인 기능구현 #5321

🔸**PR**

+ 새로운 모듈 설치시 PR message에 반드시 기재

+ PR 올리기전에 branch 반드시 확인

+ PR 올릴 경우 팀원들에게 공유

+ PR 올릴 때 issue 카드 링크해서 작성

+ 팀원에게 코드 리뷰 받은 뒤 확인하고, 꼭 본인이 merge하기

🔸**Code style**

+ ES lint를 따름

+ 팀원의 코드 이해를 위해 적절한 주석 사용 하기

+ 원활한 수정과 불필요한 diff 생성을 방지하기 위해 for, if, function 등에서 중괄호는 생략하지 않기

+ 파일 안에서 사용하는 함수는 export default 컴포넌트 함수 밑에 쓰기

+ 의미있는 구별과 이해를 위해 검색이 잘되는 이름을 짓고 줄임말은 피하기

+ 함수의 이름은 동사이거나 동사구로 한다 (변수와 구별)

+ var 사용 금지!

+ 변수가 변경되지 않는다면 되도록 const를 사용

+ 세미콜론 사용,Single quote 사용(’)