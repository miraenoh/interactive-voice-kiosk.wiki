## 문제
TTS API로 생성된 샘플 파일로 STT를 테스트하던 중

`const [response] = await sttClient.recognize(request)`  

해당 코드를 실행했을 때 response로 빈 응답을 반환함.

## 원인
config의 인코딩 정보와 오디오 파일의 정보가 달랐음.

## 해결 (console 상에서)

config에서는 LINEAR16 사용 -> LINEAR16로 변환 (sox 사용)  
https://cloud.google.com/speech-to-text/docs/troubleshooting#returns_an_empty_response