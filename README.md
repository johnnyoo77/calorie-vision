# CalorieVision - AI-Powered Nutrition Tracking

**Track Smart, Eat Smarter** 🍎🔥

A modern, AI-powered web application that allows users to upload or capture food images and instantly get calorie estimates and detailed nutritional information.

## 🚀 Features

### Core Functionality
- **AI Food Recognition**: Upload or capture food images for instant analysis
- **Calorie Estimation**: Get accurate calorie counts with confidence scores
- **Detailed Nutrition**: View macronutrients (protein, carbs, fats) and micronutrients (vitamins, minerals)
- **Portion Adjustment**: Manually adjust portion sizes for better accuracy
- **Daily Tracker**: Log meals and track daily calorie intake
- **Progress Dashboard**: Visual circular progress bars and charts

### User Experience
- **Dark/Light Theme**: Toggle between dark and light modes
- **Responsive Design**: Works seamlessly on mobile and desktop
- **Smooth Animations**: Beautiful transitions using Framer Motion
- **Gamification**: Streak tracking and achievement badges
- **Personalized Suggestions**: Goal-based meal recommendations

### Dashboard Features
- **Circular Progress**: Real-time calorie tracking with visual feedback
- **Macro Breakdown**: Protein, carbs, and fats visualization
- **Weekly Charts**: 7-day calorie overview with bar charts
- **Meal History**: Log of all scanned meals with edit/delete options
- **Goal Setting**: Weight loss, maintenance, or muscle gain targets

## 🛠️ Tech Stack

- **Frontend**: React 19 + TypeScript
- **Build Tool**: Vite 7
- **Styling**: Tailwind CSS 4
- **Animations**: Framer Motion
- **Charts**: Recharts
- **Icons**: Lucide React

## 📁 Project Structure

```
src/
├── App.tsx          # Main application component
├── index.css        # Custom styles and animations
├── main.tsx         # Entry point
└── utils/
    └── cn.ts        # Class name utility
```

## 🎨 Design Features

### Visual Elements
- **Gradient Accents**: Green to orange gradient theme
- **Glass Morphism**: Frosted glass effects on cards
- **Neon Highlights**: Vibrant accent colors for fitness focus
- **Custom Animations**: Scan lines, pulse glows, floating effects

### UI Components
- **Upload Zone**: Drag & drop image upload with camera option
- **Analysis View**: Real-time AI scanning animation
- **Results Card**: Food details with confidence score
- **Progress Circle**: Animated circular calorie tracker
- **Macro Bars**: Color-coded nutrient progress bars
- **Achievement Cards**: Badge system with unlock states

### Footer Design
- **Gradient Background**: Subtle dark gradient
- **Brand Section**: Logo and tagline
- **Quick Links**: Navigation to main sections
- **Social Icons**: Interactive social media links
- **Support Links**: Contact and help resources

## 🔧 How to Use

### Development
```bash
npm run dev
```

### Build
```bash
npm run build
```

### Preview
```bash
npm run preview
```

## 📱 User Flow

1. **Upload Image**: Click upload button or drag & drop a food image
2. **AI Analysis**: Wait for the AI to analyze the food (simulated)
3. **Review Results**: See calorie count, macros, and confidence score
4. **Adjust Portion**: Use +/- buttons to adjust portion size
5. **Add to Log**: Click "Add to Today's Log" to track the meal
6. **View Progress**: Check dashboard for daily/weekly progress
7. **Set Goals**: Configure weight loss, maintenance, or muscle gain goals

## 🎯 Goals System

### Weight Loss
- Target: 1,800 calories/day
- Focus: Calorie deficit with balanced macros

### Maintenance
- Target: 2,000 calories/day
- Focus: Balanced nutrition for current weight

### Muscle Gain
- Target: 2,500 calories/day
- Focus: Higher protein and calorie surplus

## 🏆 Gamification

### Badges
- **7-Day Streak**: Log meals for 7 consecutive days
- **Protein Master**: Hit protein goal 5 days in a row
- **Calorie Champion**: Stay within calorie goal for 10 days
- **Health Hero**: Scan 50+ meals

### Streaks
- Daily login and meal logging streak counter
- Visual fire icon with day count
- Motivational notifications

## 🎨 Color Scheme

- **Primary Green**: #10b981 (Emerald)
- **Primary Orange**: #f97316 (Orange)
- **Dark Background**: #0f172a (Slate 900)
- **Dark Card**: #1e293b (Slate 800)
- **Neon Green**: #39ff14 (Accent)

## 📊 Charts & Visualizations

- **Bar Chart**: Weekly calorie comparison
- **Pie Chart**: Macronutrient breakdown
- **Circular Progress**: Daily calorie goal tracking
- **Progress Bars**: Individual macro tracking

## 🔔 Notifications

- Meal reminders
- Goal achievement alerts
- Streak maintenance notifications

## 🌐 Responsive Design

- **Mobile**: Bottom navigation bar
- **Tablet**: Optimized grid layouts
- **Desktop**: Full navigation with sidebar

## 🚀 Future Enhancements

- Real AI integration (TensorFlow.js / Vision API)
- USDA FoodData Central API integration
- User authentication (Google / Email)
- Firebase backend for data persistence
- Fitness app integrations (Apple Health, Google Fit)
- Meal planning features
- Recipe suggestions
- Social sharing capabilities

## 📄 License

MIT License - Built for fitness enthusiasts worldwide

---

**Made with ❤️ for health-conscious individuals**

*CalorieVision - Your AI nutrition companion*
