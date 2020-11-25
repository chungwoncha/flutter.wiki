const{app, BrowserWindow, ipcMain, nativeTheme, dialog} = require('electron');
const path = require('path');
const url = require('url');
const { Notification } = require('electron');
let win
let onlineStatusWindow

app.whenReady().then(() => {
    onlineStatusWindow = new BrowserWindow({width:0, height:0, show:false})
    onlineStatusWindow.loadURL(`file://${__dirname}/online-status.html`)
})

ipcMain.on('online-status-changed', (event, status) => {
    console.log(status)
})

ipcMain.on('ondragstart', (event, filePath) => {
    event.sender.startDrag({
        file: filePath,
        icon: '/path/to/icon.png'
    })
})

function createWindow() {
    win = new BrowserWindow({width:800, height:600, webPreferences:{nodeIntegration:true}})
    win.setProgressBar(0.5)
    win.loadURL(url.format({
        pathname:path.join(__dirname, 'index.html'),
        protocol:'file:',
        slashes: true
    }))

 win.webContents.openDevTools()

 win.on('closed', () => {
     win = null
 })

/*
 * Main 프로세스에서는 navigator 개체가 없으며 이러한 이벤트를 직접 감지 할 수 없습니다.
 * 그렇기 때문에 ipc통신으로 이벤트를 Main 프로세스에 전달하였습니다.
 * navigator 객체는 브라우저와 관련된 정보를 컨트롤 합니다.
*/
 ipcMain.handle('dark-mode:toggle', () => {
    if (nativeTheme.shouldUseDarkColors) {
      nativeTheme.themeSource = 'light'
    } else {
      nativeTheme.themeSource = 'dark'
    }
    return nativeTheme.shouldUseDarkColors
  })

 ipcMain.handle('dark-mode:system', () => {
    nativeTheme.themeSouce = 'system'
 })
}

app.on('ready', createWindow)

app.on('window-all-closed', () => {
    if (process.platform !=='darwin'){
        app.quit()
    }
})

app.on('activate', () => {
    if (win === null){
        createWindow()
    }
})

