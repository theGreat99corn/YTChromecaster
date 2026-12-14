# YTChromecaster

### 유튜브는 보면 안되는 상황에서 Nest hub나 Home mini 등에 음악을 틀어놓기 위한 앱

공부하는데 노래 틀어놓으려 유튜브 켰다가 자꾸 유튜브 보게 되어서 만든 앱. (유튜브는 이제 지워버렸따!)

### 특징
1. Default Media Receiver (CC1AD845)가 아닌 YouTube Receiver (233637DE) 사용하여 Nest Hub 에서 YouTube 영상이 재생된다.
2. 작동을 명령하는 Android Device에서는 영상이 재생되지 않지만 알림 창(Notification Center) 미디어 컨트롤은 연동된다. (Wear OS 미디어 컨트롤도 연동된다.)
3. 8008 프로토콜이 아닌 최신 8009 cast V2 프로토콜이라 최신 펌웨어 기기들에서도 정상 작동한다. (Nest Hub 2세대 테스트 완료)
4. Android 17 이상에서 실행 가능하다. (OneUI 9 갤럭시 Z 폴드 6 테스트 완료)
5. 하지만 30분 재생 후 멈추는건 Nest Hub (fushia OS) 정책이라 앱에서 우회할 순 없는 것 같다...
