# Main Page
### Main Page는 홈페이지를 들어오게 되면 처음으로 보게될 홈페이지 화면입니다.
해당 페이지에서 협업 홈페이지와 게시판 홈페이지 중 선택하여 들어갈 수 있으며 로그인, mypage, admin ( admin만 기능 사용 가능 ) 페이지로 이동할 수 있습니다.
## Main Page 구상이유
### 홈페이지의 특색을 살리기 위해
프로젝트에서 협업 Tool을 사용하기 위해 방문하는 유저도 있을 것이고 게시판 기능을 사용하기 위해 방문하는 유저가 있다고 생각하였습니다. 크게 봤을 때 하나의 프로젝트 안에서 타이틀이 2개가 들어가기에 ( 협업 Tool, 게시판 ) 둘 중 어떤 타이틀을 메인으로 두고 다른 하나를 서브로 두면 홈페이지의 특색이 사라지고 서로 원활하게 융합하지 않고 따로 노는 홈페이지로 보일 수 있다고 생각하여 Main Page를 만들어 두 개의 홈페이지를 원활하게 들어갈 수 있게 만들었습니다.<br/>
<img src="https://github.com/rddckdeo/FinalProject/assets/150643230/f0255036-3c2b-4acf-8322-cc8b8d5699ba" width="700" height="370">
# 페이지 기능 설명
## 1. 페이지별 이동
<img src="https://github.com/rddckdeo/FinalProject/assets/150643230/c982195a-af4e-43ba-88e8-af413ee2d130" width="700" height="370"><br/>
### 해당 페이지에서는 5개의 페이지로 들어갈 수 있는 포털사이트의 개념으로 만들었습니다. 
로그인을 해야만 들어갈 수 있는 홈페이지와 ( Admin Page [admin만 가능], my Page, project Page ) 비회원도 이용이 가능한 홈페이지 ( Board Page )가 있으며 JSTL을 통해 Session에 있는 정보가 비어있으면 로그인 태그만 보이게, Session의 정보가 비어있지 않으면 권한에 맞는 기능만 보이게 설정을 해두었습니다. <br/>
Page의 이동은 같은 Contorller에서 처리가 가능할 경우 return으로 지정했으며 다른 Controller의 Get Mapping을 사용해야 할 경우 redirect를 사용하여 해당 주소로 이동되게 설정하였습니다. <br/>
<img src="https://github.com/rddckdeo/FinalProject/assets/150643230/9af4a00b-0d1c-4dcd-b9d9-547c805470ad" width="700" height="370">
## 2. 페이지 표시 여부
1. 로그인한 인원의 이름을 가져와서 로그인한 인원의 이름을 표시해준다.<br/>
2. admin, mypage, 로그아웃 태그가 보이게된다.<br/>
<img src="https://github.com/rddckdeo/FinalProject/assets/150643230/ef000790-7226-4f91-9e29-dd69702ea9dc" width="700" height="370">

위 내용들은 login을 할 때 DB에서 필요한 정보들을 불러와 session에 값을 넘겨주며 JSTL을 통해 session의 값을 조건으로 표시 여부를 결정하였다.<br/>
<img src="https://github.com/rddckdeo/FinalProject/assets/150643230/3fe7ac78-6f02-488f-b736-c7f290070e09" width="600" height="300">
<img src="https://github.com/rddckdeo/FinalProject/assets/150643230/4f092947-c53d-4995-86aa-0de8180b01b5" width="600" height="300">