<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>헬로 월드!</title>
    <link rel="stylesheet" type="text/css" href="./styles.css">
    <!--<script type="text/javascript" src="<c:url value='/resource/js/video.min.js'/>"></script>-->
    <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
  </head>
  <body>
    <h1>헬로 월드!</h1>
    이 애플리케이션은 node <script>document.write(process.version)</script>,
    Chrome <script>document.write(process.versions.chrome)</script>,
    Electron <script>document.write(process.versions.electron)</script>을 사용합니다.
    

    <p>
      <div style="width: 80;">
        <label>IP : </label>
        <input id = "ipadrss" value="localhost" type="text"><br>
      </div>
      <div style="width: 80;">
        <label>Port : </label>
        <input id = "port" value="80" type="text"><br>
      </div>
      <div>
        <label>Session : </label>
        <input id="session" type="text"><br>
      </div>
      <div>
        <label>ID : </label>
        <input id="cam_id" type="text"><br>
      </div>
      <div>
        <label>Pwd : </label>
        <input id="cam_pw" type="password"><br>
      </div>
      <button id="btn_enter">입력</button>
    </p>

    <panel>
      <script src="https://cdn.jsdelivr.net/npm/hls.js@latest"></script>
      <video id="video_player" width="960" height="540" controls></video>
    </panel>
    <a href="#" id="drag">Drag Me</a>

    <p>Current theme source: <strong id="theme-source">System</strong></p>
    <button id="toggle-dark-mode">Toggle Dark Mode</button>
    <button id="reset-to-system">Reset to System Theme</button>
    <script src="renderer.js"></script>
  </body>
</html>
