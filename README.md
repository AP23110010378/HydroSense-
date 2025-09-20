# HydroSense - AI-Powered Water Quality Monitoring

![HydroSense](https://img.shields.io/badge/HydroSense-Smart%20Water%20Monitoring-blue?style=for-the-badge&logo=water)
![React](https://img.shields.io/badge/React-18.2.0-blue?style=for-the-badge&logo=react)
![TensorFlow](https://img.shields.io/badge/TensorFlow-4.0.0-orange?style=for-the-badge&logo=tensorflow)

## 🎯 Problem We're Solving

Water quality crisis affects 100+ communities with multiple pollution sources including plastic waste, sewage, industrial discharge, and agricultural runoff. The lack of real-time monitoring means authorities learn about pollution days too late, and communities have no way to report pollution or participate in solutions.

## 💡 Our Solution

**HydroSense** is a comprehensive digital platform combining AI, IoT simulation, and community engagement to detect, monitor, and reduce water pollution in real-time.

### 🔧 5 Integrated Components

1. **AI Pollution Detector** - Automatically identifies pollution types from photos
2. **Real-time Water Quality Dashboard** - Monitors pH, oxygen, turbidity across multiple locations
3. **Smart Alert System** - Sends immediate SMS/email when pollution exceeds safe limits
4. **Citizen Reporting App** - Gamified platform for community pollution reporting
5. **Pollution Hotspot Map** - Visual tracking of contamination patterns

## 🛠 Tech Stack

- **Frontend**: React.js Progressive Web App (mobile-friendly)
- **Backend**: Node.js + Firebase for real-time features
- **AI**: TensorFlow.js for browser-based image classification
- **Alerts**: Twilio API for SMS, Nodemailer for emails
- **Maps**: Google Maps API for location tracking
- **Database**: Firebase Realtime Database
- **Styling**: Tailwind CSS

## 🚀 Quick Start

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Firebase project setup

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/aquaguard-krishna.git
   cd aquaguard-krishna
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure Firebase**
   - Create a Firebase project at [Firebase Console](https://console.firebase.google.com)
   - Update `src/firebase/config.js` with your Firebase configuration
   - Enable Realtime Database and Authentication

4. **Start the development server**
   ```bash
   npm start
   ```

5. **Open your browser**
   Navigate to `http://localhost:3000`

## 📱 Features

### 🤖 AI Pollution Detector
- Upload photos to instantly identify pollution types
- Supports plastic waste, oil spills, chemical contamination detection
- Real-time confidence scoring
- Mobile-optimized camera integration

### 📊 Real-time Dashboard
- Live water quality monitoring across 5 Krishna River locations
- Interactive charts showing pH, dissolved oxygen, turbidity, temperature
- Historical trend analysis
- Alert status indicators

### 🚨 Smart Alert System
- Configurable threshold monitoring
- SMS and email notifications
- Customizable alert templates
- Real-time status tracking

### 👥 Citizen Reporting
- Gamified reporting system with points and badges
- Community leaderboard
- Photo upload and GPS location
- Urgency level classification

### 🗺️ Pollution Hotspot Map
- Interactive map showing pollution incidents
- Filter by type, severity, and timeframe
- Real-time incident tracking
- Statistical analysis

## 🎮 Gamification Features

- **Points System**: Earn points for reporting pollution incidents
- **Badges**: Unlock achievements for community contributions
- **Leaderboard**: Compete with other community members
- **Levels**: Progress through different user levels

## 📊 Demo Scenarios

### Scenario 1: AI Detection
1. Navigate to "AI Detector"
2. Upload a photo of polluted water
3. Watch AI analyze and classify pollution type
4. View confidence scores and recommendations

### Scenario 2: Real-time Monitoring
1. Go to "Dashboard"
2. View live water quality data from 5 locations
3. Observe alert indicators for violations
4. Analyze historical trends

### Scenario 3: Community Reporting
1. Visit "Report" section
2. Submit a pollution incident with photos
3. Earn points and badges
4. View community leaderboard

### Scenario 4: Alert System
1. Check "Dashboard" for threshold violations
2. View alert notifications
3. Test alert system with demo alerts
4. Configure notification settings

## 🌍 Impact & SDG Alignment

### Direct SDG 14 Impact
- **Prevent marine ecosystem damage** through early pollution detection
- **Engage local communities** in water conservation efforts
- **Provide data-driven insights** for government policy decisions
- **Create sustainable behavior change** through gamification

### Real-World Application
- Government adoption for Krishna River monitoring
- Community engagement in 50+ villages around Amaravati
- Environmental NGO tool for cleanup coordination
- Educational platform for water conservation awareness

## 🔧 Configuration

### Environment Variables
Create a `.env` file in the root directory:

```env
REACT_APP_FIREBASE_API_KEY=your_api_key
REACT_APP_FIREBASE_AUTH_DOMAIN=your_auth_domain
REACT_APP_FIREBASE_DATABASE_URL=your_database_url
REACT_APP_FIREBASE_PROJECT_ID=your_project_id
REACT_APP_TWILIO_ACCOUNT_SID=your_twilio_sid
REACT_APP_TWILIO_AUTH_TOKEN=your_twilio_token
REACT_APP_GOOGLE_MAPS_API_KEY=your_maps_api_key
```

### Firebase Setup
1. Create a new Firebase project
2. Enable Authentication (Email/Password)
3. Enable Realtime Database
4. Update security rules for public read access
5. Configure Firebase config in `src/firebase/config.js`

## 📱 Progressive Web App

The application is built as a PWA with:
- Offline functionality
- Mobile-responsive design
- App-like experience
- Push notifications support

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Krishna River communities for inspiration
- Andhra Pradesh government for environmental data
- TensorFlow.js team for AI capabilities
- Firebase for real-time infrastructure

## 📞 Contact

- **Project Lead**: [Your Name]
- **Email**: [your.email@example.com]
- **GitHub**: [@your-username](https://github.com/your-username)

---

**AquaGuard Krishna** - Protecting our rivers, one report at a time. 🌊
