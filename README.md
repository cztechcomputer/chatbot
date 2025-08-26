# 🤖 Premium N8N Embedded Chat Interface

<div align="center">

![N8N Chat Interface](https://img.shields.io/badge/n8n-Premium%20Chat%20Interface-FF6D5A?style=for-the-badge&logo=n8n)
![Vue.js](https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Web Components](https://img.shields.io/badge/Web%20Components-29ABE2?style=for-the-badge&logo=webcomponents.org&logoColor=white)

**Transform your website with a premium, professional AI chat interface powered by n8n workflows!**

[🚀 Live Demo](#demo) • [📖 Documentation](#installation) • [🎨 Premium Features](#premium-features) • [🤝 Contributing](#contributing)

</div>

---

## ✨ What's New in Premium Version

The **Premium N8N Embedded Chat Interface** is a complete redesign featuring:

- 🎨 **Modern Glassmorphism Design** - Beautiful backdrop blur effects and premium aesthetics
- ⚡ **Smooth Animations** - Professional transitions and micro-interactions
- 🌙 **Built-in Dark Mode** - Automatic theme detection with seamless switching
- 📱 **Responsive Design** - Perfect on all devices with adaptive layouts
- 🎯 **Quick Actions** - Pre-built suggestion buttons for better UX
- 🔄 **Auto-scroll** - Smart message positioning and smooth scrolling
- 💬 **Typing Indicators** - Professional loading animations
- 🎨 **10+ Color Themes** - Extensive customization options
- 🔒 **Enterprise Ready** - Security-focused and production-ready

![Premium Chat Interface](./docs/premium_preview.gif)

## 🚀 Quick Start

### 1. Add to Your Website

```html
<!-- Add the premium script -->
<script src="https://cdn.jsdelivr.net/npm/n8n-embedded-chat-interface@latest/output/index.js"></script>

<!-- Add the premium chat interface -->
<n8n-embedded-chat-interface 
  label="Premium AI Assistant" 
  hostname="https://your-n8n-webhook.com/webhook/:id" 
  open-on-start="false">
</n8n-embedded-chat-interface>
```

### 2. Configure Your n8n Workflow

Create a webhook trigger in n8n that accepts:
```json
{
  "chatInput": "Hello, how are you?",
  "sessionId": "xxx"
}
```

And returns:
```json
{
  "output": "Hi! I'm your AI assistant. How can I help you today?",
  "sessionId": "xxx"
}
```

**That's it!** 🎉 Your website now has a premium AI chatbot.

## 🎨 Premium Features

### ✨ Modern Design System
- **Glassmorphism Effects** - Beautiful backdrop blur and transparency
- **Gradient Backgrounds** - Professional color schemes
- **Smooth Animations** - 60fps transitions and micro-interactions
- **Premium Typography** - Optimized fonts and spacing

### 🌙 Dark Mode Support
- **Automatic Detection** - Respects user's system preferences
- **Seamless Switching** - Instant theme changes
- **Customizable** - Override with your own color schemes

### 📱 Responsive & Accessible
- **Mobile-First Design** - Perfect on all screen sizes
- **Keyboard Navigation** - Full accessibility support
- **Screen Reader Ready** - ARIA labels and semantic HTML

### 🎯 Enhanced User Experience
- **Quick Action Buttons** - Pre-built suggestions for new users
- **Typing Indicators** - Professional loading animations
- **Auto-scroll** - Smart message positioning
- **Character Counter** - Real-time input feedback

### 🎨 Extensive Customization
```html
<n8n-embedded-chat-interface 
  label="Your Brand Assistant"
  hostname="your-webhook-url"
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

## 🏢 Enterprise Features

### 🔒 Security & Performance
- **XSS Protection** - Built-in content sanitization
- **CSP Compatible** - Works with strict security policies
- **Lightweight** - Optimized bundle size (< 100KB gzipped)
- **Fast Loading** - Lazy loading and efficient rendering

### 📊 Analytics Ready
- **Event Tracking** - Built-in analytics hooks
- **Session Management** - Persistent conversation history
- **Performance Monitoring** - Response time tracking

### 🔧 Developer Friendly
- **TypeScript Support** - Full type safety
- **Modular Architecture** - Easy to extend and customize
- **Comprehensive Documentation** - Detailed API reference

## 🎨 Premium Themes

### Corporate Blue
```html
primary-color="#2563eb"
secondary-color="#64748b"
background-color="#f8fafc"
text-color="#1e293b"
```

### Modern Dark
```html
primary-color="#3b82f6"
background-color="#111827"
text-color="#f9fafb"
surface-color="#1f2937"
```

### Creative Purple
```html
primary-color="#9333ea"
secondary-color="#a855f7"
background-color="#faf5ff"
text-color="#581c87"
```

## 🛠️ Development

### Local Setup
```bash
git clone https://github.com/symbiosika/n8n-embedded-chat-interface
cd n8n-embedded-chat-interface
npm install
npm run dev
```

### Build for Production
```bash
npm run build
```

### Run Premium Demo
```bash
# Create demo file
cp demo/index.html.sample demo/index.html

# Start demo server
npm run demo
```

Visit: `http://localhost:8000/demo/`

## 📈 Performance Metrics

- **Bundle Size**: < 100KB (gzipped)
- **Load Time**: < 200ms
- **Animation FPS**: 60fps
- **Memory Usage**: < 5MB
- **Browser Support**: Chrome 90+, Firefox 88+, Safari 14+

## 🏆 Why Choose Premium?

| Feature | Basic | Premium |
|---------|-------|---------|
| Modern Design | ❌ | ✅ |
| Dark Mode | ❌ | ✅ |
| Smooth Animations | ❌ | ✅ |
| Quick Actions | ❌ | ✅ |
| Typing Indicators | ❌ | ✅ |
| Auto-scroll | ❌ | ✅ |
| 10+ Color Themes | ❌ | ✅ |
| Enterprise Support | ❌ | ✅ |

## 🤝 Contributing

We welcome contributions! 🎉

<div align="center">

**Love the project? Give us a ⭐ on GitHub!**

[⭐ Star on GitHub](https://github.com/symbiosika/n8n-embedded-chat-interface) • [🐛 Report Bug](https://github.com/symbiosika/n8n-embedded-chat-interface/issues) • [💡 Request Feature](https://github.com/symbiosika/n8n-embedded-chat-interface/issues)

</div>

## 📄 License

This project is licensed under the Apache 2.0 License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Ready to transform your website with premium AI chat?** 🚀

[Get Started Now](#quick-start) • [View Live Demo](#demo) • [Read Documentation](#installation)

</div>
