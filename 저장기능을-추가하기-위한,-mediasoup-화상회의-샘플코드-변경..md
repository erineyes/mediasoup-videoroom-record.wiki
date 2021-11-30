# 저장기능을 위한 변경사항
## 클라이언트 영역
1. 브라우저기반 WebRTC 화상회의의 경우, 특히 크롬브라우저일경우 설정된 범위내에서 영상의 해상도가 cpu의 점유율에 따라 변경되는 옵션이 존재함. 
   해상도 변경시 저장하는 서버쪽에서 동영상(webm container)를 만들때 에러를 유발함.
   해결 방법 : 브라우저에서 카메라 접근시 사용하는 video mediaContraints 타입의 width/height에 대한 min/max/ideal 값을 하나로 통일해야 함.
   (샘플 코드의 public/RoomClient.js 파일의 306라인부터 참고)

2. 레코딩 시작완료 종료완료에 대한 이벤트를 수신하기 위한 코드 추가(샘플 코드의 public/RoomClient.js 파일의 265~276 라인)
3. 