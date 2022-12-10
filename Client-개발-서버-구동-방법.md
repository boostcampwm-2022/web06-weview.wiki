## Client 개발 서버 구동 방법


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
6. 정상 실행됐다면 터미널에 다음과 같은 화면을 확인할 수 있다.<br/><img width="274" alt="정상 동작 시 화면" src="https://user-images.githubusercontent.com/83356118/203978758-5b978189-cf81-44b3-a72e-218771e70775.png">


## Server 개발 서버 구동 방법


1. weview 폴더를 만들 경로에 `git clone https://github.com/boostcampwm-2022/web06-WeView.git`를 입력한다.
2. server 디렉토리로 이동하기 위해 `cd web06-WeView/server`
3. server 디렉토리 내에 `.env` 파일을 생성하고 아래 내용을 입력한다.
```
NODE_ENV=local
TARGET_ORIGIN=http://localhost:5173

AUTH_GITHUB_CLIENT_ID=[Github에서 발급받은 로컬용 Client-ID]
AUTH_GITHUB_SECRET_KEY=[Github에서 발급받은 로컬용 Secret-Key]

DB_HOST=localhost
DB_PORT=[DB 포트번호]
DB_USERNAME=[DB 유저]
DB_PASSWORD=[DB 비밀번호]
DB_NAME=[DB 이름]

MONGO_HOST=localhost
MONGO_PORT=[MongoDB 포트번호]
MONGO_NAME=[MongoDB 이름]

JWT_ACCESS_SECRET=[JWT 액세스 토큰 SECRET]
JWT_ACCESS_TIME=[JWT 액세스 토큰 유효기간]
JWT_REFRESH_SECRET=[JWT 리프레시 토큰 SECRET]
JWT_REFRESH_TIME=[JWT 리프레시 토큰 유효기간]

NCP_ACCESS_KEY=[NCP 액세스 키]
NCP_SECRET_KEY=[NCP 시크릿 키]
NCP_UPLOAD_IMAGE_SIZE=10485760
NCP_UPLOAD_EXPIRES=3600
NCP_UPLOAD_BUCKET=[NCP 버킷 이름]

SCHEDULER_SERVER_URL=http://localhost:8080
```
4. 의존성 설치를 위해 `npm install`을 통해 모듈을 설치한다.
5. `npm run start` 명령어를 통해 터미널에 표시된 로컬 개발서버를 브라우저에서 구동하여 확인한다.<br/>
http://localhost:8000/
6. 정상 실행됐다면 터미널에 다음과 같은 화면을 확인할 수 있다.
![image](https://user-images.githubusercontent.com/55542546/206842418-68552b72-5a4b-4b13-a7a8-8a551ea3daf0.png)
