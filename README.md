# 🏠 Smart Door - Khóa Cửa Thông Minh

## Tổng quan dự án

**Dự án**: BLKLab_PRJ03_Khoa_Cua_Thong_Minh_Smart_Door  
**Nhóm**: Nhóm 11  
**Mục tiêu**: Hệ thống khóa cửa thông minh với AI, Face ID, QR Code, Voice Control

---

## 📦 Cấu trúc dự án

```
BLKLab_PRJ03_Khoa_Cua_Thong_Minh_Smart_Door/
├── 🔧 Hardware (Arduino)
│   ├── BLKLab_PRJ03_Khoa_Cua_Thong_Minh_Smart_Door.ino  (71 KB)
│   ├── data_config.h                                     (677 B)
│   ├── icon.h                                            (144 KB)
│   ├── mybutton.h                                        (3.5 KB)
│   └── index_html.h                                      (6.8 KB)
│
├── 💻 Web App
│   ├── index.html                                        (29 KB)
│   └── firmware.txt                                      (71 KB)
│
├── 📱 Mobile App (NEW!)
│   ├── index.html                                        (8.7 KB)
│   ├── styles.css                                        (13.9 KB)
│   ├── app.js                                            (16.6 KB)
│   ├── manifest.json                                     (897 B)
│   ├── sw.js                                             (1.7 KB)
│   ├── icon-192.png                                      (689 KB)
│   ├── icon-512.png                                      (756 KB)
│   ├── README.md                                         (4.7 KB)
│   ├── DEPLOY.md                                         (10+ KB)
│   └── SUMMARY.md                                        (8+ KB)
│
└── 📄 Documentation
    └── COMPARISON.md                                     (9.2 KB)
```

---

## 🎯 3 Phiên bản

### 1️⃣ Hardware (Arduino Firmware)
**File**: `BLKLab_PRJ03_Khoa_Cua_Thong_Minh_Smart_Door.ino`

**Mô tả**: Code chạy trên Arduino ESP32/ESP8266

**Tính năng**:
- ✅ RFID reader
- ✅ Servo motor (mở/khóa cửa)
- ✅ Keypad (nhập mật khẩu)
- ✅ DHT11 (nhiệt độ/độ ẩm)
- ✅ OLED display
- ✅ PIR sensor (cảm biến chuyển động)
- ✅ Buzzer (cảnh báo)
- ✅ Blynk IoT integration

**Platform**: Arduino IDE  
**Board**: ESP32/ESP8266  
**Libraries**: Blynk, Servo, RFID, DHT, Adafruit SSD1306

---

### 2️⃣ Web App (Desktop)
**Folder**: `web_app/`

**File chính**: `index.html` (29 KB, all-in-one)

**Tính năng**:
- ✅ Mở cửa từ xa
- ✅ Face ID (nhận diện khuôn mặt)
- ✅ QR Code scan & generate
- ✅ Voice AI (Gemini/Groq)
- ✅ 4 chế độ hoạt động
- ✅ Quản lý RFID
- ✅ Nhật ký hoạt động
- ✅ Real-time sync với Blynk

**Công nghệ**:
- HTML5 + CSS3 (inline)
- Vanilla JavaScript
- Face-api.js
- QRCode.js + jsQR
- Blynk API
- Speech Recognition/Synthesis

**Ưu điểm**:
- ✅ 1 file duy nhất
- ✅ Không cần install
- ✅ Desktop-optimized
- ✅ Dễ test/debug

**Nhược điểm**:
- ❌ Không tối ưu cho mobile
- ❌ Không offline
- ❌ Không installable

---

### 3️⃣ Mobile App (PWA) ⭐ NEW!
**Folder**: `mobile_app/`

**Files**: 10 files, modular architecture

**Tính năng**:
- ✅ **100% features như Web App**
- ✅ **PWA**: Installable như app native
- ✅ **Offline**: Service Worker caching
- ✅ **Mobile-first**: Touch-optimized UI
- ✅ **Bottom Navigation**: Native-like UX
- ✅ **App Shortcuts**: Quick actions
- ✅ **Responsive**: Mọi kích thước màn hình

**Công nghệ**:
- HTML5 (semantic)
- CSS3 (mobile-first, modular)
- JavaScript ES6+ (modular)
- PWA (Service Worker + Manifest)
- Same libraries như Web App

**Ưu điểm**:
- ✅ Mobile-optimized UX
- ✅ Cài đặt như app thật
- ✅ Hoạt động offline
- ✅ Better camera access
- ✅ System notifications
- ✅ Modular & scalable

**Nhược điểm**:
- ❌ Nhiều files hơn
- ❌ Cần HTTPS cho PWA features

---

## 📊 So sánh 3 phiên bản

| Tiêu chí | Hardware | Web App | Mobile App |
|----------|----------|---------|------------|
| **Platform** | Arduino | Desktop | Smartphone |
| **Language** | C++ | HTML/JS | HTML/JS |
| **UI** | OLED | Browser | PWA |
| **Install** | Flash to board | Bookmark | Home screen |
| **Offline** | ✅ Always | ❌ | ✅ PWA |
| **Camera** | ❌ | Webcam | Front/Back |
| **Voice** | ❌ | Desktop mic | Phone mic |
| **Files** | 5 files | 1 file | 10 files |
| **Size** | ~220 KB | 29 KB | 45 KB + icons |
| **Best for** | Hardware | Desktop | Daily use |

---

## 🔄 Workflow tổng thể

```
┌──────────────┐
│   Arduino    │ ← Hardware control
│   ESP32/8266 │    - RFID, Servo, Sensors
└──────┬───────┘
       │
       │ WiFi
       ↓
┌──────────────┐
│  Blynk Cloud │ ← IoT Platform
│  (Virtual    │    - V0: Open door
│   Pins)      │    - V1-V8: Controls
└──────┬───────┘
       │
       │ REST API
       ↓
┌──────────────────────────────┐
│     User Interfaces          │
├──────────────┬───────────────┤
│   Web App    │  Mobile App   │
│  (Desktop)   │  (Phone PWA)  │
├──────────────┼───────────────┤
│ Face-api.js  │  Face-api.js  │
│ QR Code      │  QR Code      │
│ Voice AI     │  Voice AI     │
└──────────────┴───────────────┘
       │              │
       └──────┬───────┘
              ↓
       ┌────────────┐
       │  Gemini AI │
       │  Groq AI   │ ← Voice commands
       └────────────┘
```

---

## ⚙️ Cài đặt & Sử dụng

### 1. Hardware Setup

```bash
1. Mở Arduino IDE
2. Cài thư viện: Blynk, Servo, RFID, DHT, SSD1306
3. Chọn board: ESP32/ESP8266
4. Upload file .ino
5. Kết nối phần cứng theo sơ đồ
```

### 2. Web App (Desktop)

```bash
# Cách 1: Mở trực tiếp
cd web_app
# Double click index.html

# Cách 2: HTTP Server
python -m http.server 8000
# Mở: http://localhost:8000
```

### 3. Mobile App (Phone)

```bash
# Development
cd mobile_app
python -m http.server 8000
# Hoặc dùng local-web-server với HTTPS

# Production (Recommended)
1. Deploy lên Netlify/Vercel
2. Mở URL trên phone
3. Install app (Add to Home Screen)
```

**Chi tiết**: Xem `mobile_app/DEPLOY.md`

---

## 🎨 Features Chi tiết

### Core Features (Có ở cả 3 phiên bản)

#### 🔐 Bảo mật
- **RFID**: Quản lý thẻ từ (Arduino)
- **Keypad**: Nhập mật khẩu 4 số (Arduino)
- **Face ID**: Nhận diện khuôn mặt (Web/Mobile)
- **QR Code**: Tạo mã khách 5 phút (Web/Mobile)
- **Cảnh báo**: Buzzer + PIR sensor (Arduino)

#### 🚪 Điều khiển cửa
- **Mở từ xa**: Blynk V0
- **4 chế độ**: 
  - Security (RFID + Password)
  - Auto (Sensor)
  - Add Card
  - Remove Card

#### 📊 Giám sát
- **Nhiệt độ/Độ ẩm**: DHT11 sensor (Arduino)
- **OLED**: Hiển thị status (Arduino)
- **Web Dashboard**: Real-time data (Web/Mobile)
- **Activity Log**: Lưu 50 events (Web/Mobile)

#### 🎙️ AI Voice (Web/Mobile only)
- **Gemini AI**: Google's AI model
- **Groq AI**: Fast inference (llama-3.1)
- **Tiếng Việt**: Speech recognition
- **Commands**: "Mở cửa", "Bật cảnh báo", etc.

---

## 🔑 API Keys cần thiết

### 1. Blynk Token
```
Lấy từ: Blynk Console (blynk.cloud)
Dùng cho: Arduino + Web App + Mobile App
Format: "AbCdEfGhIjKlMnOpQrStUvWxYz"
```

### 2. AI API Key

**Option A: Gemini** (Recommended)
```
Lấy từ: https://makersuite.google.com/app/apikey
Free tier: Generous limits
Format: "AIza..."
```

**Option B: Groq** (Faster)
```
Lấy từ: https://console.groq.com
Free tier: Good limits
Format: "gsk_..."
```

---

## 📱 Hướng dẫn cài Mobile App

### Android

1. **Deploy lên Netlify**:
   - Vào [app.netlify.com/drop](https://app.netlify.com/drop)
   - Kéo folder `mobile_app` vào
   - Copy URL

2. **Cài đặt trên phone**:
   - Mở URL trên Chrome/Edge
   - Menu ⋮ → "Cài đặt ứng dụng"
   - Xác nhận
   - App xuất hiện trên Home Screen ✨

### iOS

1. **Deploy** (giống Android)

2. **Cài đặt**:
   - Mở URL trên Safari
   - Share button 
   - "Add to Home Screen"
   - Done! ✨

### Cấu hình

1. Mở app
2. Nhấn ⚙️ (Settings)
3. Nhập **Blynk Token**
4. Nhập **AI API Key**
5. Lưu → Reload

---

## 🎯 Use Cases

### Web App - Khi nào dùng?
✅ **Phù hợp**:
- Quản lý từ máy tính
- Development/Testing
- Screen lớn, nhiều thông tin
- Không cần install

### Mobile App - Khi nào dùng? ⭐
✅ **Phù hợp**:
- **Sử dụng hàng ngày**
- Mở cửa khi về nhà
- Camera tốt hơn (Face/QR)
- Cần offline access
- Native-like experience

### Arduino - Vai trò
✅ **Nhiệm vụ**:
- Hardware control
- Local authentication (RFID/Keypad)
- Sensors & actuators
- Offline operation

---

## 🚀 Roadmap & Improvements

### Đã hoàn thành ✅
- ✅ Arduino firmware
- ✅ Web App (desktop)
- ✅ Mobile App (PWA)
- ✅ Face ID integration
- ✅ QR Code support
- ✅ Voice AI (Gemini/Groq)
- ✅ Full documentation

### Có thể cải thiện 🔧
- 📱 **Push Notifications**: Firebase Cloud Messaging
- 🔔 **Real-time Alerts**: WebSocket cho updates
- 📊 **Analytics**: Dashboard với charts
- 👥 **Multi-user**: User management
- 🔐 **Advanced Security**: 2FA, biometrics
- 🌐 **Multi-language**: i18n support
- 🎨 **Themes**: Dark/Light mode toggle
- 📸 **Photo Logs**: Lưu ảnh khi mở cửa

---

## 🏆 Highlights

### Điểm mạnh của dự án

1. **Full-stack IoT**: Hardware + Cloud + Web + Mobile
2. **Modern AI**: Face recognition + Voice control
3. **Progressive Web App**: Installable, offline-capable
4. **User-friendly**: Touch-optimized, intuitive UI
5. **Well-documented**: README, guides, comparisons
6. **Modular**: Easy to maintain & extend
7. **Premium Design**: Modern aesthetics

### Công nghệ tiên tiến

- ✅ **ESP32/ESP8266**: WiFi-enabled microcontroller
- ✅ **Blynk IoT**: Cloud platform
- ✅ **Face-api.js**: Browser-based face recognition
- ✅ **PWA**: Modern web capabilities
- ✅ **AI Voice**: Gemini & Groq integration
- ✅ **Service Workers**: Offline support

---

## 📚 Documentation

| File | Mô tả |
|------|-------|
| `mobile_app/README.md` | Mobile app overview |
| `mobile_app/DEPLOY.md` | Deployment guide |
| `mobile_app/SUMMARY.md` | Features summary |
| `COMPARISON.md` | Web vs Mobile comparison |

---

## 👨‍💻 Development

### Tech Stack

**Hardware**:
- Arduino C++
- ESP32/ESP8266
- Sensors & actuators

**Backend/Cloud**:
- Blynk IoT Platform
- REST API

**Frontend**:
- HTML5, CSS3, JavaScript
- Face-api.js, QRCode.js
- PWA (Service Worker)

**AI**:
- Google Gemini AI
- Groq (Meta Llama 3.1)

### IDE/Tools

- Arduino IDE (hardware)
- VS Code (web/mobile)
- Chrome DevTools (testing)
- Git (version control)

---

## 📄 License

MIT License - Free to use, modify, and distribute

---

## 🎉 Kết luận

Dự án **Smart Door** đã hoàn thành với **3 phiên bản**:

1. ✅ **Hardware** (Arduino): Physical control
2. ✅ **Web App**: Desktop management  
3. ✅ **Mobile App**: Daily usage ⭐

### Recommendation

**Để trải nghiệm tốt nhất**:
- 🔧 **Arduino**: Setup hardware
- 💻 **Web App**: Initial config & testing
- 📱 **Mobile App**: Daily usage

**Hoặc đơn giản hơn**:
- **Arduino** + **Mobile App** = Perfect combo! 🎯

---

**Made with ❤️ by Nhóm 11**

**Powered by**:
- Arduino
- Blynk IoT
- Google Gemini AI
- Groq AI
- Face-api.js

---

## 📞 Support

Nếu có vấn đề:
1. Check documentation files
2. Review troubleshooting sections
3. Check browser console (F12)
4. Verify API keys
5. Test internet connection

**Happy coding! 🚀**
# Smart-Door
