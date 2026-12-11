<template>
  <div class="rdp-wrapper">
    <div ref="displayRef" class="display"></div>
    <textarea ref="clipboardRef" class="clipboard-textarea"></textarea>
    <button ref="fullscreenBtnRef" class="fullscreen-btn" @click="toggleFullscreen">⛶</button>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, nextTick } from 'vue'
import { getToken } from '../../services/api'
import Guacamole from 'guacamole-common-js'

const displayRef = ref(null)
const clipboardRef = ref(null)
const fullscreenBtnRef = ref(null)

let client = null
let remoteClipboardText = ''
let lastLocalClipboard = ''
let ignoreNextClipboardChange = false
let clipboardSyncEnabled = true
let clipboardCheckInterval = null
let touchCleanup = null

let isDragging = false
let hasMoved = false
let startX = 0
let startY = 0
let offsetX = 0
let offsetY = 0
const dragThreshold = 5

function isAutoSyncEnabled() {
  return clipboardSyncEnabled
}

async function readClipboard() {
  if (document.hidden) return ''

  if (navigator.clipboard) {
    try {
      return await navigator.clipboard.readText()
    } catch (err) {
      if (err.name !== 'NotAllowedError') { }
    }
  }

  const textarea = clipboardRef.value
  if (!textarea) return ''
  textarea.value = ''
  textarea.select()

  try {
    if (document.execCommand('paste')) {
      return textarea.value
    }
  } catch (err) { }

  return ''
}

async function writeClipboard(text) {
  if (navigator.clipboard) {
    try {
      await navigator.clipboard.writeText(text)
      return true
    } catch (err) { }
  }

  const textarea = clipboardRef.value
  if (!textarea) return false
  textarea.value = text
  textarea.select()

  try {
    return document.execCommand('copy')
  } catch (err) {
    console.error('Failed to write clipboard:', err)
    return false
  }
}

async function sendClipboardToRemote(showAlert = true) {
  if (!client) {
    if (showAlert) alert('客户端未初始化')
    return
  }

  const text = await readClipboard()
  if (!text) {
    if (showAlert) alert('剪贴板为空或无法读取')
    return
  }

  if (text === lastLocalClipboard) return

  try {
    var stream = client.createClipboardStream('text/plain')
    var writer = new Guacamole.StringWriter(stream)
    writer.sendText(text)
    writer.sendEnd()
    lastLocalClipboard = text
    if (showAlert) alert('已发送剪贴板内容到远程桌面')
  } catch (err) {
    if (showAlert) alert('发送失败: ' + err.message)
  }
}

async function pasteFromRemote(showAlert = true) {
  if (!remoteClipboardText) {
    if (showAlert) alert('远程剪贴板为空')
    return
  }

  ignoreNextClipboardChange = true
  if (await writeClipboard(remoteClipboardText)) {
    if (showAlert) alert('已从远程桌面复制内容到本地剪贴板')
  } else {
    if (showAlert) alert('复制失败，请手动复制')
  }
  setTimeout(() => { ignoreNextClipboardChange = false }, 500)
}

// 触摸屏手势处理
// 库自带的 Guacamole.Mouse.Touchscreen 只在抬手时才按下左键，因此无法按住拖动；
// 且检测到多指时直接终止手势，因此无法双指滚动。这里自行实现。
function setupTouchHandlers(element, guacClient) {
  const target = new Guacamole.Mouse.Event.Target()

  target.onEach(['mousedown', 'mousemove', 'mouseup'], e => {
    guacClient.sendMouseState(e.state)
  })

  const LEFT = Guacamole.Mouse.State.Buttons.LEFT
  const RIGHT = Guacamole.Mouse.State.Buttons.RIGHT
  const UP = Guacamole.Mouse.State.Buttons.UP
  const DOWN = Guacamole.Mouse.State.Buttons.DOWN

  const LONG_PRESS_MS = 500
  const MOVE_THRESHOLD = 8
  const SCROLL_STEP = 20
  // 延迟按下左键，给双指手势留出判定时间，避免双指起手时先发出一次单击
  const PRESS_DELAY = 200
  // 双击判定：间隔与落点偏差（Windows 默认双击有效范围只有几个像素，
  // 而手指两次落点通常相差十几像素，需要把第二次点击吸附到第一次的位置）
  const DOUBLE_TAP_MS = 500
  const DOUBLE_TAP_DISTANCE = 30

  let mode = 'none' // 'none' | 'drag' | 'scroll'
  let pressed = false
  let pressTimer = null
  let longPressTimer = null
  let longPressTriggered = false
  let startX = 0
  let startY = 0
  let moved = false
  let lastTapTime = 0
  let lastTapX = 0
  let lastTapY = 0
  let scrollAnchorY = null
  let scrollAccum = 0

  function moveTo(touch) {
    target.move(Guacamole.Position.fromClientPosition(element, touch.clientX, touch.clientY))
  }

  function onTouchStart(e) {
    if (e.touches.length === 1) {
      // 单指：延迟按下左键（见 PRESS_DELAY），兼顾双指手势判定
      const touch = e.touches[0]
      const isDoubleTap = (Date.now() - lastTapTime <= DOUBLE_TAP_MS) &&
        Math.abs(touch.clientX - lastTapX) <= DOUBLE_TAP_DISTANCE &&
        Math.abs(touch.clientY - lastTapY) <= DOUBLE_TAP_DISTANCE

      mode = 'drag'
      longPressTriggered = false
      moved = false
      pressed = false
      // 双击时沿用第一次点击的坐标，保证远端两次按下位置完全一致
      startX = isDoubleTap ? lastTapX : touch.clientX
      startY = isDoubleTap ? lastTapY : touch.clientY
      e.preventDefault()
      target.move(Guacamole.Position.fromClientPosition(element, startX, startY))
      // 双击的第二次点击不再参与长按判定
      if (!isDoubleTap) {
        // 长按只做标记，等抬手时再发右键；期间一旦开始移动则取消，避免打断拖动
        longPressTimer = window.setTimeout(() => {
          longPressTriggered = true
        }, LONG_PRESS_MS)
      }
      // 延迟按下左键：若这期间第二根手指落下，会取消按下，不会产生误单击
      pressTimer = window.setTimeout(() => {
        pressTimer = null
        if (mode === 'drag' && !pressed) {
          target.press(LEFT)
          pressed = true
        }
      }, PRESS_DELAY)
    } else if (e.touches.length === 2) {
      // 双指：进入滚动模式，撤销尚未发出的单击
      if (pressTimer) {
        window.clearTimeout(pressTimer)
        pressTimer = null
      }
      if (longPressTimer) {
        window.clearTimeout(longPressTimer)
        longPressTimer = null
      }
      if (pressed) {
        target.release(LEFT)
        pressed = false
      }
      mode = 'scroll'
      e.preventDefault()
      scrollAnchorY = (e.touches[0].clientY + e.touches[1].clientY) / 2
      scrollAccum = 0
    }
  }

  function onTouchMove(e) {
    if (mode === 'drag' && e.touches.length === 1) {
      const touch = e.touches[0]
      // 移动超过阈值则取消长按，避免拖动时误触发右键
      if (Math.abs(touch.clientX - startX) > MOVE_THRESHOLD ||
          Math.abs(touch.clientY - startY) > MOVE_THRESHOLD) {
        moved = true
        // 已开始移动：取消长按，保证按住拖动不会被右键菜单打断
        longPressTriggered = false
        if (longPressTimer) {
          window.clearTimeout(longPressTimer)
          longPressTimer = null
        }
        // 确认是拖动而不是双指手势：此时才按下左键，先回到落点再跟随移动
        if (!pressed) {
          if (pressTimer) {
            window.clearTimeout(pressTimer)
            pressTimer = null
          }
          target.move(Guacamole.Position.fromClientPosition(element, startX, startY))
          target.press(LEFT)
          pressed = true
        }
      }
      e.preventDefault()
      if (pressed) moveTo(touch)
    } else if (mode === 'scroll' && e.touches.length === 2) {
      e.preventDefault()
      const avgY = (e.touches[0].clientY + e.touches[1].clientY) / 2
      if (scrollAnchorY === null) {
        scrollAnchorY = avgY
        return
      }
      // 手指上滑 → 向下滚动，手指下滑 → 向上滚动
      scrollAccum += scrollAnchorY - avgY
      scrollAnchorY = avgY
      while (scrollAccum >= SCROLL_STEP) {
        target.click(DOWN)
        scrollAccum -= SCROLL_STEP
      }
      while (scrollAccum <= -SCROLL_STEP) {
        target.click(UP)
        scrollAccum += SCROLL_STEP
      }
    }
  }

  function onTouchEnd(e) {
    if (longPressTimer) {
      window.clearTimeout(longPressTimer)
      longPressTimer = null
    }
    if (pressTimer) {
      window.clearTimeout(pressTimer)
      pressTimer = null
    }
    // 多指中只抬起一部分时，不结束当前手势
    if (e.touches.length > 0) return

    if (mode === 'drag') {
      if (!pressed) {
        // 抬手早于延迟时间：补发一次完整单击
        target.press(LEFT)
        target.release(LEFT)
      } else {
        target.release(LEFT)
        // 长按且未移动：判定为右键
        if (longPressTriggered) target.click(RIGHT)
      }
      if (!moved && !longPressTriggered) {
        // 记录轻点位置与时间，供下一次点击判断是否为双击
        lastTapTime = Date.now()
        lastTapX = startX
        lastTapY = startY
      }
    }
    mode = 'none'
    pressed = false
    longPressTriggered = false
    scrollAnchorY = null
    scrollAccum = 0
  }

  element.addEventListener('touchstart', onTouchStart, { passive: false })
  element.addEventListener('touchmove', onTouchMove, { passive: false })
  element.addEventListener('touchend', onTouchEnd, { passive: false })
  element.addEventListener('touchcancel', onTouchEnd, { passive: false })

  return () => {
    if (longPressTimer) window.clearTimeout(longPressTimer)
    if (pressTimer) window.clearTimeout(pressTimer)
    element.removeEventListener('touchstart', onTouchStart)
    element.removeEventListener('touchmove', onTouchMove)
    element.removeEventListener('touchend', onTouchEnd)
    element.removeEventListener('touchcancel', onTouchEnd)
  }
}

async function connect() {
  try {
    await nextTick()

    if (!displayRef.value) {
      console.error('Display element not found')
      return
    }

    const width = window.innerWidth
    const height = window.innerHeight

    const data = await getToken(width, height)
    const token = data.token

    const tunnel = new Guacamole.WebSocketTunnel('wss://' + window.location.host + '/guacamole/')
    client = new Guacamole.Client(tunnel)

    client.onerror = function (error) {
      console.error('Guacamole error:', error)
      alert('Connection error: ' + error.message)
    }

    client.onstatechange = function (state) { }

    client.onclipboard = function (stream, mimetype) {
      const reader = new Guacamole.StringReader(stream)
      reader.ontext = function (text) {
        remoteClipboardText = text
        if (isAutoSyncEnabled()) {
          pasteFromRemote(false)
        }
      }
      reader.onend = function () { }
    }

    async function checkLocalClipboard() {
      if (!isAutoSyncEnabled()) return
      if (!client) return

      try {
        const currentText = await readClipboard()
        if (currentText && currentText !== lastLocalClipboard && !ignoreNextClipboardChange) {
          await sendClipboardToRemote(false)
        }
      } catch (err) { }
    }

    clipboardCheckInterval = setInterval(checkLocalClipboard, 1000)

    displayRef.value.innerHTML = ''
    const displayElement = client.getDisplay().getElement()
    displayRef.value.appendChild(displayElement)

    const mouse = new Guacamole.Mouse(displayElement)
    mouse.onEach(['mousedown', 'mouseup', 'mousemove', 'mousewheel'],
      e => client.sendMouseState(e.state))

    // 触摸屏设备：点按=左键，按住拖动=拖拽，长按=右键，双指上下滑动=滚轮
    if (touchCleanup) touchCleanup()
    touchCleanup = setupTouchHandlers(displayElement, client)

    const keyboard = new Guacamole.Keyboard(window)
    keyboard.onkeydown = keysym => client.sendKeyEvent(1, keysym)
    keyboard.onkeyup = keysym => client.sendKeyEvent(0, keysym)

    client.connect('token=' + token)
  } catch (error) {
    console.error('Failed to connect:', error)
    alert('Failed to connect: ' + error.message)
  }
}

function toggleFullscreen(e) {
  if (!hasMoved) {
    if (!document.fullscreenElement) {
      document.documentElement.requestFullscreen().catch(err => { })
    } else {
      document.exitFullscreen().catch(err => { })
    }
  }
  hasMoved = false
}

function onDragStart(e) {
  const btn = fullscreenBtnRef.value
  if (!btn) return

  isDragging = true
  hasMoved = false
  startX = e.clientX
  startY = e.clientY
  const rect = btn.getBoundingClientRect()
  offsetX = e.clientX - rect.left
  offsetY = e.clientY - rect.top
}

function onDragMove(e) {
  if (!isDragging) return

  const dx = Math.abs(e.clientX - startX)
  const dy = Math.abs(e.clientY - startY)

  if (dx > dragThreshold || dy > dragThreshold) {
    hasMoved = true
    const btn = fullscreenBtnRef.value
    if (!btn) return
    btn.classList.add('dragging')

    let x = e.clientX - offsetX
    let y = e.clientY - offsetY

    const maxX = window.innerWidth - btn.offsetWidth
    const maxY = window.innerHeight - btn.offsetHeight

    x = Math.max(0, Math.min(x, maxX))
    y = Math.max(0, Math.min(y, maxY))

    btn.style.left = x + 'px'
    btn.style.top = y + 'px'
    btn.style.right = 'auto'
  }
}

function onDragEnd() {
  if (isDragging) {
    isDragging = false
    const btn = fullscreenBtnRef.value
    if (btn) btn.classList.remove('dragging')
  }
}

function onResize() {
  if (client) {
    client.disconnect()
  }
  connect()
}

onMounted(() => {
  nextTick(() => {
    connect()
  })

  const btn = fullscreenBtnRef.value
  if (btn) btn.addEventListener('mousedown', onDragStart)
  document.addEventListener('mousemove', onDragMove)
  document.addEventListener('mouseup', onDragEnd)
  window.addEventListener('resize', onResize)
})

onUnmounted(() => {
  if (touchCleanup) {
    touchCleanup()
    touchCleanup = null
  }
  if (clipboardCheckInterval) {
    clearInterval(clipboardCheckInterval)
  }
  if (client) {
    client.disconnect()
  }

  const btn = fullscreenBtnRef.value
  if (btn) btn.removeEventListener('mousedown', onDragStart)
  document.removeEventListener('mousemove', onDragMove)
  document.removeEventListener('mouseup', onDragEnd)
  window.removeEventListener('resize', onResize)
})
</script>

<style scoped>
.rdp-wrapper {
  width: 100vw;
  height: 100vh;
  position: fixed;
  top: 0;
  left: 0;
  margin: 0;
  padding: 0;
  background-color: #000;
}

.display {
  width: 100%;
  height: 100%;
  /* 禁止浏览器把触摸手势识别为滚动/缩放，避免与远程桌面的触控操作冲突 */
  touch-action: none;
}

.clipboard-textarea {
  position: fixed;
  left: -9999px;
  top: -9999px;
  width: 1px;
  height: 1px;
}

.fullscreen-btn {
  position: fixed;
  top: 20px;
  right: 20px;
  width: 40px;
  height: 40px;
  background: rgba(0, 0, 0, 0.2);
  border: none;
  border-radius: 8px;
  color: white;
  font-size: 20px;
  cursor: move;
  z-index: 1000;
  transition: background 0.3s;
  display: flex;
  align-items: center;
  justify-content: center;
  user-select: none;
}

.fullscreen-btn:hover {
  background: rgba(0, 0, 0, 0.4);
}

.fullscreen-btn.dragging {
  cursor: grabbing;
  background: rgba(0, 0, 0, 0.5);
}
</style>
