### ios 문제 해결
Android는 정상 동작  
ios에서 보이스 재생부터 되지 않음

### Receipt dialog 문제
Receipt dialog가 첫 주문 성공시에는 출력되나 두번째부터는 출력되지 않음

### 도중 중단
[client]
1. 녹음 버튼에 X 버튼 추가
2. 그만 하겠다고 녹음
[server]
중단 endpoint, 로직 처리

### Client 시각장애인용 기능
녹음/녹음중단 화면 더블클릭/더블터치로 인식

### Server scheduler
일정시간 이상 지난 conversation 삭제

### 메뉴검색 로직변경
현재 띄어쓰기가 있거나 띄어쓰기가 다른 메뉴는 인식이 안됨

### 주문완료후 음성삭제 리퀘스트
GCS의 유저보이스 삭제하도록

### Client side CORS 설정 삭제
Server 상에서 설정했음

### console.logs() 삭제
client, server에서 불필요한 로그들 삭제하고 필요한 로그들 삽입