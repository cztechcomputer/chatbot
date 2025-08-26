# 🚀 Hướng dẫn Deploy lên VPS và Nhúng dự án

## 📋 **Bước 1: Chuẩn bị files**

### Files cần upload lên VPS:
```
output/
├── index.js (312.84 KB)
└── n8n-embedded-chat-interface.css (5.49 KB)
```

## 🌐 **Bước 2: Upload lên VPS**

### **Cách 1: Sử dụng SCP**
```bash
# Upload thư mục output lên VPS
scp -r output/ username@your-vps-ip:/var/www/html/chat/

# Hoặc upload vào thư mục public_html
scp -r output/ username@your-vps-ip:/home/username/public_html/chat/
```

### **Cách 2: Sử dụng SFTP**
```bash
# Kết nối SFTP
sftp username@your-vps-ip

# Tạo thư mục
mkdir chat

# Upload files
put -r output/* chat/
```

### **Cách 3: Sử dụng Git (nếu có repository)**
```bash
# Trên VPS
git clone https://github.com/your-username/n8n-embedded-chat-interface.git
cd n8n-embedded-chat-interface
npm install
npm run build
```

## 📁 **Bước 3: Cấu trúc thư mục trên VPS**

### **Cấu trúc đề xuất:**
```
/var/www/html/
├── your-website/
│   ├── index.html
│   ├── css/
│   └── js/
└── chat/
    ├── index.js
    └── n8n-embedded-chat-interface.css
```

### **Hoặc:**
```
/home/username/public_html/
├── your-website/
│   ├── index.html
│   ├── css/
│   └── js/
└── chat/
    ├── index.js
    └── n8n-embedded-chat-interface.css
```

## 🔧 **Bước 4: Cấu hình Web Server**

### **Nginx Configuration:**
```nginx
server {
    listen 80;
    server_name your-domain.com;
    root /var/www/html;
    index index.html;

    # CORS headers cho chat interface
    location /chat/ {
        add_header 'Access-Control-Allow-Origin' '*';
        add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
        add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range';
        
        if ($request_method = 'OPTIONS') {
            add_header 'Access-Control-Allow-Origin' '*';
            add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
            add_header 'Access-Control-Allow-Headers' 'DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range';
            add_header 'Access-Control-Max-Age' 1728000;
            add_header 'Content-Type' 'text/plain; charset=utf-8';
            add_header 'Content-Length' 0;
            return 204;
        }
    }

    # Gzip compression
    location ~* \.(js|css)$ {
        gzip on;
        gzip_vary on;
        gzip_min_length 1024;
        gzip_types text/plain text/css application/javascript application/json;
    }
}
```

### **Apache Configuration (.htaccess):**
```apache
# Enable CORS
Header always set Access-Control-Allow-Origin "*"
Header always set Access-Control-Allow-Methods "GET, POST, OPTIONS"
Header always set Access-Control-Allow-Headers "DNT,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Range"

# Gzip compression
<IfModule mod_deflate.c>
    AddOutputFilterByType DEFLATE text/plain
    AddOutputFilterByType DEFLATE text/html
    AddOutputFilterByType DEFLATE text/xml
    AddOutputFilterByType DEFLATE text/css
    AddOutputFilterByType DEFLATE application/xml
    AddOutputFilterByType DEFLATE application/xhtml+xml
    AddOutputFilterByType DEFLATE application/rss+xml
    AddOutputFilterByType DEFLATE application/javascript
    AddOutputFilterByType DEFLATE application/x-javascript
</IfModule>

# Cache control
<IfModule mod_expires.c>
    ExpiresActive on
    ExpiresByType text/css "access plus 1 year"
    ExpiresByType application/javascript "access plus 1 year"
</IfModule>
```

## 📝 **Bước 5: Đoạn mã nhúng cho VPS**

### **Cách 1: Sử dụng đường dẫn tuyệt đối**
```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website của bạn</title>
    
    <!-- Script từ VPS -->
    <script type="module" src="https://your-domain.com/chat/index.js"></script>
</head>
<body>
    <h1>Chào mừng đến với website của tôi</h1>
    <p>Nội dung website của bạn...</p>
    
    <!-- Chat interface -->
    <n8n-embedded-chat-interface 
        label="MrKhổng Mạnh"
        hostname="https://your-n8n-webhook.com/webhook/:id"
        open-on-start="false">
    </n8n-embedded-chat-interface>
</body>
</html>
```

### **Cách 2: Sử dụng đường dẫn tương đối**
```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website của bạn</title>
    
    <!-- Script từ thư mục local -->
    <script type="module" src="./chat/index.js"></script>
</head>
<body>
    <h1>Chào mừng đến với website của tôi</h1>
    <p>Nội dung website của bạn...</p>
    
    <!-- Chat interface -->
    <n8n-embedded-chat-interface 
        label="MrKhổng Mạnh"
        hostname="https://your-n8n-webhook.com/webhook/:id"
        open-on-start="false">
    </n8n-embedded-chat-interface>
</body>
</html>
```

### **Cách 3: Sử dụng subdomain**
```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Website của bạn</title>
    
    <!-- Script từ subdomain -->
    <script type="module" src="https://chat.your-domain.com/index.js"></script>
</head>
<body>
    <h1>Chào mừng đến với website của tôi</h1>
    <p>Nội dung website của bạn...</p>
    
    <!-- Chat interface -->
    <n8n-embedded-chat-interface 
        label="MrKhổng Mạnh"
        hostname="https://your-n8n-webhook.com/webhook/:id"
        open-on-start="false">
    </n8n-embedded-chat-interface>
</body>
</html>
```

## 🎨 **Bước 6: Tùy chỉnh nâng cao**

### **Với màu sắc tùy chỉnh:**
```html
<n8n-embedded-chat-interface 
    label="MrKhổng Mạnh"
    hostname="https://your-n8n-webhook.com/webhook/:id"
    primary-color="#667eea"
    secondary-color="#764ba2"
    background-color="#f8fafc"
    text-color="#1f2937"
    accent-color="#3b82f6"
    surface-color="#ffffff"
    border-color="#e2e8f0"
    success-color="#10b981"
    warning-color="#f59e0b"
    error-color="#ef4444"
    open-on-start="false">
</n8n-embedded-chat-interface>
```

### **Với auto-start:**
```html
<n8n-embedded-chat-interface 
    label="MrKhổng Mạnh"
    hostname="https://your-n8n-webhook.com/webhook/:id"
    open-on-start="true"
    initial-message="Xin chào! Tôi có thể giúp gì cho bạn?">
</n8n-embedded-chat-interface>
```

## 🔍 **Bước 7: Kiểm tra và Troubleshooting**

### **Kiểm tra files:**
```bash
# Trên VPS
ls -la /var/www/html/chat/
curl -I https://your-domain.com/chat/index.js
curl -I https://your-domain.com/chat/n8n-embedded-chat-interface.css
```

### **Kiểm tra CORS:**
```bash
# Test CORS
curl -H "Origin: https://your-website.com" \
     -H "Access-Control-Request-Method: GET" \
     -H "Access-Control-Request-Headers: X-Requested-With" \
     -X OPTIONS \
     https://your-domain.com/chat/index.js
```

### **Kiểm tra performance:**
```bash
# Test gzip compression
curl -H "Accept-Encoding: gzip" -I https://your-domain.com/chat/index.js
```

## 🚀 **Bước 8: Monitoring và Maintenance**

### **Log monitoring:**
```bash
# Nginx logs
tail -f /var/log/nginx/access.log
tail -f /var/log/nginx/error.log

# Apache logs
tail -f /var/log/apache2/access.log
tail -f /var/log/apache2/error.log
```

### **Performance monitoring:**
```bash
# Check file sizes
du -h /var/www/html/chat/

# Check load times
curl -w "@curl-format.txt" -o /dev/null -s https://your-domain.com/chat/index.js
```

## 📊 **Kết quả:**

Sau khi hoàn thành, bạn sẽ có:
- ✅ **Chat interface** hoạt động trên VPS
- ✅ **Tên "MrKhổng Mạnh"** hiển thị
- ✅ **Thiết kế premium** với glassmorphism
- ✅ **CORS enabled** cho cross-domain requests
- ✅ **Gzip compression** cho performance tốt
- ✅ **Caching** cho static files

**Chúc bạn deploy thành công!** 🎉
