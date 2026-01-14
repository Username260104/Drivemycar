# Hand Tracking Driving Sim

Three.js와 MediaPipe를 활용한 가상 운전 시뮬레이션 프로토타입입니다.

## 실행 방법 (How to Run)

웹캠 접근 권한(MediaDevices API)은 보안상의 이유로 **Secure Context(HTTPS)** 또는 **localhost** 환경에서만 작동합니다.
단순히 `index.html` 파일을 더블 클릭해서 열면 웹캠이 작동하지 않을 수 있습니다.

### 방법 1: VS Code 'Live Server' 확장 프로그램 사용 (권장)
1. VS Code에서 `index.html` 파일을 엽니다.
2. 우측 하단의 `Go Live` 버튼을 클릭하거나, 에디터에서 우클릭 후 `Open with Live Server`를 선택합니다.
3. 브라우저가 열리면 웹캠 권한을 허용합니다.

### 방법 2: Python HTTP Server 사용
터미널에서 프로젝트 폴더로 이동 후 다음 명령어를 실행합니다:

```bash
# Python 3.x
python -m http.server
```

그 후 브라우저에서 `http://localhost:8000`으로 접속합니다.

## 조작 방법 (Controls)

- **오른손 (핸들)**: 
  - 화면에 보이는 오른손의 기울기에 따라 차(카메라)가 좌우로 이동합니다.
  - 실제 핸들을 잡고 돌리는 것처럼 손을 회전시켜 보세요.
  
- **왼손 (가속)**:
  - **주먹 쥐기**: 가속 (Speed Up)
  - **손 펴기**: 감속/정지 (Slow Down/Stop)
