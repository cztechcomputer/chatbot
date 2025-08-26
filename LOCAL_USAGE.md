# 🚀 Hướng dẫn sử dụng dự án Local

## ✅ Dự án đã được cấu hình để sử dụng local

### 📋 **Các file đã được tạo:**

1. **`test-local.html`** - File test đơn giản
2. **`demo/index.html`** - Demo đầy đủ tính năng
3. **`output/index.js`** - Build file chính
4. **`output/n8n-embedded-chat-interface.css`** - CSS styles

### 🌐 **Cách truy cập:**

#### **1. Demo đầy đủ:**
```
http://localhost:8000/demo/
```

#### **2. Test đơn giản:**
```
http://localhost:8000/test-local.html
```

#### **3. Development server:**
```
http://localhost:5173/
```

### 📝 **Đoạn mã nhúng cho dự án local:**

#### **Cách 1: Sử dụng localhost (cho development)**
```html
<!-- Script -->
<script type="module" src="http://localhost:8000/output/index.js"></script>

<!-- Component -->
<n8n-embedded-chat-interface 
    label="MrKhổng Mạnh"
    hostname="https://your-n8n-webhook.com/webhook/:id"
    open-on-start="false">
</n8n-embedded-chat-interface>
```

#### **Cách 2: Sử dụng relative path (cho production)**
```html
<!-- Script -->
<script type="module" src="./output/index.js"></script>

<!-- Component -->
<n8n-embedded-chat-interface 
    label="MrKhổng Mạnh"
    hostname="https://your-n8n-webhook.com/webhook/:id"
    open-on-start="false">
</n8n-embedded-chat-interface>
```

### 🔧 **Các lệnh quan trọng:**

#### **Build dự án:**
```bash
npm run build
```

#### **Chạy development server:**
```bash
npm run dev
```

#### **Chạy demo server:**
```bash
npx http-server . -p 8000
```

#### **Kiểm tra TypeScript:**
```bash
npm run type-check
```

### 🎯 **Tính năng đã được cập nhật:**

- ✅ **Tên chat:** "MrKhổng Mạnh"
- ✅ **Thiết kế premium:** Glassmorphism, animations
- ✅ **Dark mode:** Tự động phát hiện
- ✅ **Quick actions:** Nút gợi ý
- ✅ **Auto-scroll:** Tự động cuộn tin nhắn
- ✅ **Typing indicators:** Animation loading
- ✅ **Responsive:** Hoạt động trên mọi thiết bị

### 🚀 **Cách test:**

1. **Mở browser** và truy cập `http://localhost:8000/demo/`
2. **Click vào nút chat** ở góc phải dưới
3. **Test các tính năng:**
   - Dark mode toggle
   - Quick action buttons
   - Typing animations
   - Responsive design

### 📦 **Deploy lên production:**

1. **Copy thư mục `output/`** lên server
2. **Sử dụng relative path** trong đoạn mã nhúng
3. **Cấu hình n8n webhook** với URL thực tế

### 🔍 **Troubleshooting:**

#### **Nếu không load được:**
- Kiểm tra server có chạy không: `curl http://localhost:8000/`
- Kiểm tra file build: `ls -la output/`
- Kiểm tra console browser để xem lỗi

#### **Nếu có lỗi CORS:**
- Sử dụng `npx http-server . -p 8000 --cors`
- Hoặc cấu hình CORS trong n8n webhook

### 🎉 **Kết quả:**

Bây giờ bạn đang sử dụng **phiên bản local** của dự án với:
- Tên "MrKhổng Mạnh"
- Thiết kế premium
- Tất cả tính năng mới
- Không phụ thuộc vào CDN

**Chúc bạn test thành công!** 🚀
