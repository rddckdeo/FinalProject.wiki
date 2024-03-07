# Main Page
Main Page는 홈페이지를 들어오게 되면 처음으로 보게될 홈페이지 화면입니다.
해당 페이지에서 협업 홈페이지와 게시판 홈페이지 중 선택하여 들어갈 수 있으며 로그인, mypage, admin ( admin만 기능 사용 가능 ) 페이지로 이동할 수 있습니다.
<p align="center">
  <img src="https://github.com/rddckdeo/FinalProject/assets/150643230/f0255036-3c2b-4acf-8322-cc8b8d5699ba" width="700" height="370">
</p>
## Main Page 구상이유
프로젝트에서 협업 Tool을 사용하기 위해 방문하는 유저도 있을 것이고 게시판 기능을 사용하기 위해 방문하는 유저가 있다고 생각하였습니다. 크게 봤을 때 하나의 프로젝트 안에서 타이틀이 2개가 들어가기에 ( 협업 Tool, 게시판 ) 둘 중 어떤 타이틀을 메인으로 두고 다른 하나를 서브로 두면 홈페이지의 특색이 사라지고 서로 원활하게 융합하지 않고 따로 노는 홈페이지로 보일 수 있다고 생각하여 Main Page를 만들어 두 개의 홈페이지를 원활하게 들어갈 수 있게 만들었습니다.
<br>

### 로그인 시 페이지 변경점
<p align="center">
  <img src="https://github.com/rddckdeo/FinalProject/assets/150643230/a8aa2591-626c-40d6-9edd-132bad7ff3c3" width="700" height="370">
</p>
로그인을 진행하게 되면 2가지 달라지는 점이 있다.<br>
1. 로그인한 인원의 이름을 가져와서 로그인한 인원의 이름을 표시해준다.
<p align="center">
  <img src="https://github.com/rddckdeo/FinalProject/assets/150643230/903d3217-7423-4201-9ff0-fa8bff13f7c1" width="300" height="150">
</p>
2. admin, mypage, 로그아웃 태그가 보이게된다.
<p align="center">
  <img src="https://github.com/rddckdeo/FinalProject/assets/150643230/07aaa4f5-63d7-4728-850b-e3af435ffff7" width="500" height="120">
</p>
위 내용들은 login을 할 때 DB에서 필요한 정보들을 불러와 session에 값을 넘겨주며 JSTL을 통해 session의 값을 조건으로 표시 여부를 결정하였다.
<p align="center">
  <img src="https://github.com/rddckdeo/FinalProject/assets/150643230/3fe7ac78-6f02-488f-b736-c7f290070e09" width="600" height="300">
</p>
<p align="center">
  <img src="https://github.com/rddckdeo/FinalProject/assets/150643230/4f092947-c53d-4995-86aa-0de8180b01b5" width="500" height="250">
</p>
