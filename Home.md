보고서

-registerForm.jsp 에서 폼을 통해 아이디, 비밀번호, 이름, 성별, 이메일을 입력 받은 후 DoRegister.java로 데이터를 보내도록 하였습니다.

-DoRegister.java에서는 먼저 getParameter를 통해 입력한 데이터를 이용해 새로운 customer 객체를 생성한 후 기존에 생성된 아이디와 겹치지 않는다면 registerSuccess.jsp로 페이지를 전환하고 customer 데이터를 보냈습니다. 만약 중복되는 아이디라면 error.jsp로 페이지를 전환하여 생성하지 않도록 했습니다.

-registerSuccess.jsp 에서는 Expression Language를 이용해서 전달받은 customer 계정정보를 출력하도록 하였습니다.