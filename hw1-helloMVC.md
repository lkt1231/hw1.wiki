제목 : model , view , controller 를 만들어 회원가입과 로그인 기능을 구현

설명 : 

1. 'go to register page'를 눌러 registerForm에서 정보들을 입력해 제출합니다.

제출한 정보들은 action에 의해 DoRegister.java 로 갑니다. 

2. 넘어간 정보들은 getInstance에 의해 service와 customer 객체를 만듭니다.

addcustomer에 의해 인스턴스를 추가합니다.

3. 입력한 정보들이 알맞게 들어갔다면 registerSuccess로 갑니다.

'go to home page'를 눌러 다시 첫 화면으로 갑니다.

4. 'go to login page'를 눌러 입력했던 id와 p/w를 맞게 입력합니다.

login 메소드로 넘어간 정보들이 저장된 인스턴스들과 맞는지 DoLogin.java에서 처리합니다. 

loginSuccess로 넘어갑니다. 


**그 외 

login시 저장된 정보가 아닐 경우 다시 처음 화면으로 갈 수 있는 href를 설정해 두었습니다.


