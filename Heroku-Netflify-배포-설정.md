## Heroku
Github automatic 배포: server
### 디렉토리 설정
1. Config var 추가: PROJECT_PATH: server
2. Buildpack 추가: https://github.com/timanovsky/subdir-heroku-buildpack.git 추가후 최상단에 놓기
### 환경변수
예: process.env.MONGO_URI
* Config var 추가: MONGO_URI: 사용할 mongodb uri
### Google Application Credentials 환경변수
1. Buildpack 추가: https://github.com/buyersight/heroku-google-application-credentials-buildpack.git
2. Config var 추가: GOOGLE_APPLICATION_CREDENTIALS: google-credentials.json
3. Config var 추가: GOOGLE_CREDENTIALS: {json key파일 내용}
4. 배포시 buildpack에서 google-credentials.jon 파일 자동 생성하여 설정해줌
### 실시간 로그 보기
1. heroku login으로 로그인
2. heroku apps로 앱 이름 확인
3. 앱 이름 포함하여 로그확인 명령어: heroku logs --app voice-kiosk-server --tail

## Netlify
Github automatic 배포: client
### 디렉토리 설정
* Base directory: client
* Build command: npm run build
* Publish directory: client/dist
* Settings-Functions-Functions directory: client/functions
### netfliy toml 파일
* client 폴더에 netlify.toml 생성
### Redirect 설정
Vue app은 internal routing 방식의 single page app  
redirect 설정을 안하면 direct access를 했을 때 Page not found error가 발생함
* netlify.toml 파일에 다음과 같이 삽입
```
[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```