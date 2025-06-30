## Web App vs Mobile app

Criteria | Web App | Mobile App
-- | -- | --
✅ Pros |   |  
Development Speed | Faster to build and test | May take longer due to platform-specific development (e.g., iOS/Android)
Deployment | Easy to deploy via web hosting platforms (e.g. Vercel, Netlify) | Requires building and possibly submitting to app stores
Accessibility | Accessible via any modern browser; no installation needed | Can access native features (e.g., push notifications, offline access)
Platform Compatibility | Works across devices (desktop, tablet, phone) with responsive design | Native performance and feel on mobile devices
Sharing & Feedback | Easy to share with users and supervisors via a simple link | Must share APK/TestFlight link or install manually
Tooling & Debugging | Mature and easy-to-use browser dev tools | Mobile debugging can be more complex
❌ Cons |   |  
Limited Native Features | Cannot easily access device-specific features (e.g., camera, sensors) | Can require more permissions and privacy handling
Offline Functionality | Needs extra work for offline access (e.g., Service Workers, PWA) | Can work offline more naturally
UX Consistency | Depends on good responsive design | Can offer smoother UX with native components
Setup Complexity | Generally simpler | More complex setup with emulators, SDKs, device testing
Time Investment | Better suited to shorter timelines | Higher time investment, less ideal for 6-week scope


## Which languages to use
1. Front-end: React, Vite and Material UI for styling
2. Back-end: Flask
3. Database: PostgreSQL
4. Deployment: Netlify 