const { ipcRenderer } = require('electron');
const video = document.getElementById("video_player");

let ip = document.getElementById("ipadrss");
let cam_id = document.getElementById("cam_id");
let cam_pw = document.getElementById("cam_pw");
let port = document.getElementById("port");
let cam_session = document.getElementById("session");

const ipChecked = /^(([0-9]|[1-9][0-9]|1[0-9][0-9]|2[0-4][0-9]|25[0-5])\.){3}([0-9]|[1-9][0-9]|1[0-9]{2}|2[0-4][0-9]|25[0-5])$$/;

const myNotification = new Notification('Title', {
    body: 'Notification from the Renderer process'
})

myNotification.onclick = () => {
  console.log('Notification clicked')
}

const alertOnlineStatus = () => { window.alert(navigator.onLine ? 'online' : 'offline') }

window.addEventListener('online', alertOnlineStatus)
window.addEventListener('offline', alertOnlineStatus)

alertOnlineStatus()

const updateOnlineStatus = () => { ipcRenderer.send('online-status-changed', navigator.onLine ? 'online' : 'offline') }

window.addEventListener('online', updateOnlineStatus)
window.addEventListener('offline', updateOnlineStatus)

updateOnlineStatus()

document.getElementById('drag').ondragstart = (event) => {
  event.preventDefault()
  ipcRenderer.send('ondragstart', '/absolute/path/to/the/item')
}

document.getElementById('toggle-dark-mode').addEventListener('click', async() => {
    const isDarkMode = await ipcRenderer.invoke('dark-mode:toggle')
    document.getElementById('theme-source').innerHTML = isDarkMode ? 'Dark' : 'Light'
})

document.getElementById('reset-to-system').addEventListener('click', async() => {
    await ipcRenderer.invoke('dark-mode:system')
    document.getElementById('theme-source').innerHTML = 'System'
})


document.getElementById('video_player').onload = () => {
  let videoSrc = 'http://192.168.0.99/live/video1.m3u8';

  if (Hls.isSupported()) {
    const hls = new Hls();

    hls.loadSource(videoSrc);
    hls.attachMedia(video);
   
    hls.on(Hls.Events.MANIFEST_PARSED, () => {
      video.play();
    });
  } else if (video.canPlayType('application/vnd.apple.mpegurl')) {
    video.src = videoSrc;
    video.addEventListener('canplay', () => {
      video.play();
    });
  }
  hls.autoplay = 'autoplay';
}

document.getElementById("btn_enter").onclick = (event) => {
  if (ip.value === "" || port.value == "" || cam_session.value == "") {
    alert("ip, port, session 값이 비어 있습니다.");
  } else if (ip.value.toLowerCase() === "localhost" ||ipChecked.test(ip.value)) {
    let httpIp = `http://`;
    if (cam_id.value !== "" && cam_pw.value !== "")
      httpIp += `${cam_id.value}:${cam_pw.value}@`;
    httpIp += `${ip.value}:${port.value}/${cam_session.value}`;
    alert(httpIp);
    player(httpIp);
  } else {
    alert("ip 주소가 잘못 입력 되었습니다.");
    cam_session.value = "";
    ip.value = "";
  }
  return true;
}

function player(srcIp) {
  alert(srcIp);
  let videoSrc = 'http://192.168.0.99/live/video1.m3u8';

  if (Hls.isSupported()) {
    const hls = new Hls();

    hls.loadSource(videoSrc);
    hls.attachMedia(video);
   
    hls.on(Hls.Events.MANIFEST_PARSED, () => {
      video.play();
    });
  } else if (video.canPlayType('application/vnd.apple.mpegurl')) {
    video.src = videoSrc;
    video.addEventListener('canplay', () => {
      video.play();
    });
  }
  hls.autoplay = 'autoplay';
}