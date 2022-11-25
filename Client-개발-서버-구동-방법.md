# Client 개발 서버 구동 방법


1. weview 폴더를 만들 경로에 `git clone https://github.com/boostcampwm-2022/web06-WeView.git`를 입력한다.
2. client 디렉토리로 이동하기 위해 `cd web06-WeView/client`
3. client 디렉토리 내에 `.env.local` 파일을 생성하고 아래 내용을 입력한다.
```
VITE_SERVER_URL = "http://localhost:8000"
VITE_LOCAL_URL = "http://localhost:5173"
VITE_GITHUB_AUTH_SERVER_URL = "https://github.com/login/oauth/authorize?client_id=[Github에서 발급받은 로컬용 Client-ID]&scope=email"
VITE_API_MODE = "mock"
``` 
4. 의존성 설치를 위해 `npm install`을 통해 모듈을 설치한다.
5. `npm run dev` 명령어를 통해 터미널에 표시된 로컬 개발서버를 브라우저에서 구동하여 확인한다.<br/>
(Vite의 기본 개발서버 주소는 [http://localhost:5173/](http://localhost:5173/)이다.)
6. 정상 실행됐다면 터미널에 다음과 같은 화면을 확인할 수 있다.
<img width="274" style="float:center;" alt="정상 동작 시 화면" src="https://user-images.githubusercontent.com/83356118/203978758-5b978189-cf81-44b3-a72e-218771e70775.png">
