#helloMVC
**Model**
* Customer.java
* CustomerService.java

**View**
* loginForm.jsp
* loginSuccess.jsp
* loginFail.jsp
* registerForm.jsp
* registerSuccess.jsp
* registerFail.jsp

**Controller**
* index.java
* Home.java
* DoLogin.java
* DoRegister   
　　　　　　　　　  
　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　
　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　
*  index.jsp   

  : helloMVC를 실행시켰을 때 첫 page로 사용자가 누른 링크에 따라 action(login or register)을 Home에 전달
  
   *  Home.java   
     : index에서 전달받은 action에 따라 loginForm과 registerForm을 보여줌   
　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　
*  loginForm.jsp   
  : 사용자의 login page로 사용자가 입력한 id와 password를 doLogin에 전달
   *  DoLogin.java   
     : loginForm에서 전달받은 id와 password를 CustomerService의 login메소드 리턴값에 따라 loginSuccess와 loginFail을 보여줌

      *  loginSuccess.jsp   
        : 사용자가 입력한 id와 password가 customers의 정보와 일치할 때 보여지는 page　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　index page가 링크를 통해 바로 연결됨
      *  loginFail.jsp   
        : 사용자가 입력한 id와 password가 customers의 정보와 일치하지 않을 때 보여지는 page　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　index, login, register page가 링크를 통해 바로 연결됨   
　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　
*  registerForm.jsp   
  : 사용자의 register page로 사용자가 입력한 정보(id, password, name, gender, email)를 doRegister에 전달
   *  DoRegister.java   
     : registerForm에서 전달받은 사용자의 정보를 CustomerService의 findCustomoer메소드 리턴값에 따라 registerSuccess와 registerFail을 보여줌

      *  registerSuccess.jsp  
        : 사용자가 입력한 정보 중 id가 customers에 존재하지 않을 때 보여지는 회원가입 성공 page　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　index, login page가 링크를 통해 바로 연결됨
      *  registerFail.jsp   
        : 사용자가 입력한 정보 중 id가 customers에 이미 존재하는 id일 때 보여지는 page　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　index, register page가 링크를 통해 바로 연결됨   
　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　
*  Customer.java  
  : 사용자의 정보(id, password, name, gender, email)를 담고 있는 class

*  CustomerService.java  
  : key가 Customer의 id이고 value가 Customer 객체인 HashMap으로 Customer를 관리하는 class　　　　　　　　　　　　　　　addCustomer() 메소드로 가입한 사용자를 추가　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　findCustomer() 메소드로 존재하는 사용자를 찾음　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　login() 메소드로 사용자가 입력한 id와 password가 일치하는지 확인