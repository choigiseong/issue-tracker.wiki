# Web

![image](https://user-images.githubusercontent.com/60220562/122630602-e6a8eb80-d0ff-11eb-9e33-b2fb99c93e49.png)
기본 flow  

1. https://github.com/login/oauth/authorize?client_id=4e0168ba02f62f435d04 
git 로그인 페이지로 이동

2. http://localhost:3000/git/auth?code=39fe881a1ffde886b402
리다이렉트된 곳에서 code를 얻는다.(39fe881a1ffde886b402)

3. http://52.78.45.48:8080/git/login/web?code=39fe881a1ffde886b402
코드를 붙여서 백엔드 서버에 요청 post

4.![image](https://user-images.githubusercontent.com/60220562/122630534-64202c00-d0ff-11eb-85fb-578c52474c19.png)
token을 받아서 스토리지에 저장

5. 권한이 필요한 요청 (create,modify...)시 header Authorization에 token을 담아서 요청을 보냄

# ios

1. https://github.com/login/oauth/authorize?client_id=a29c360109b82f566f16 
git 로그인 페이지로 이동

2. ios앱?code=39fe881a1ffde886b402
리다이렉트된 곳에서 code를 얻는다.(39fe881a1ffde886b402)

3. http://52.78.45.48:8080/git/login/ios?code=39fe881a1ffde886b402
코드를 붙여서 백엔드 서버에 요청  post

4.![image](https://user-images.githubusercontent.com/60220562/122630534-64202c00-d0ff-11eb-85fb-578c52474c19.png)
token을 받아서 스토리지에 저장

5. 권한이 필요한 요청 (create,modify...)시 header Authorization에 token을 담아서 요청을 보냄