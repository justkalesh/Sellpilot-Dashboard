# SellPilot Dashboard

A modern, responsive e-commerce analytics dashboard built with React, TypeScript, and Tailwind CSS.

## Features

- 🎨 **Modern Design**: Clean, airy layout with soft shadows and rounded corners
- 🌙 **Dark/Light Theme**: Complete theme switching with smooth transitions
- 📊 **Analytics Dashboard**: KPI cards, revenue charts, and growth metrics
- 🗺️ **Interactive Maps**: World map with country-based analytics
- 📋 **Data Tables**: Sortable, filterable tables with pagination
- 🎭 **Animations**: Smooth micro-interactions with Framer Motion
- 📱 **Responsive**: Works perfectly on desktop and mobile devices
- ⚡ **Fast**: Optimized performance with modern React patterns

## Tech Stack

- **React 18** with TypeScript
- **Tailwind CSS** for styling
- **shadcn/ui** components
- **Framer Motion** for animations
- **Recharts** for data visualization
- **React Simple Maps** for world map
- **Lucide React** for icons

## Getting Started

### Prerequisites

- Node.js 16+ and npm
- Modern web browser

### Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the development server:**
   ```bash
   npm start
   ```

3. **Open your browser:**
   Navigate to `http://localhost:3000`

### Available Scripts

- `npm start` - Runs the app in development mode
- `npm build` - Builds the app for production
- `npm test` - Launches the test runner
- `npm eject` - Ejects from Create React App (one-way operation)

## Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── ui/             # shadcn/ui components
│   ├── Sidebar.tsx     # Navigation sidebar
│   ├── TopBar.tsx      # Top navigation bar
│   ├── KPICards.tsx    # Key performance indicators
│   ├── RevenueChart.tsx # Revenue analytics chart
│   ├── CountryMap.tsx  # World map component
│   └── RecentOrders.tsx # Orders table
├── pages/              # Page components
├── hooks/              # Custom React hooks
├── lib/                # Utility functions
├── types/              # TypeScript type definitions
└── index.css           # Global styles and Tailwind
```

## Design System

### Colors
- **Background**: #F6F7FB (light) / #0B0D12 (dark)
- **Surface**: #FFFFFF (light) / #0F172A (dark)
- **Primary**: #6C5CE7 (violet)
- **Success**: #22C55E
- **Danger**: #EF4444
- **Info**: #3B82F6

### Typography
- **Font**: Inter (with Geist fallback)
- **Headings**: Tight tracking (-0.2px to -0.5px)
- **Numerals**: Tabular numbers with negative tracking

### Components
- **Cards**: Rounded-2xl with soft shadows
- **Buttons**: Multiple variants with hover states
- **Inputs**: Rounded-full search inputs
- **Badges**: Status indicators with color coding

## Features Overview

### Dashboard
- KPI cards with delta indicators
- Revenue analytics with animated charts
- Growth by country with interactive map
- Recent orders table with sorting/filtering

### Analytics
- Traffic sources breakdown
- Device analytics
- Conversion metrics
- Performance indicators

### All Pages
- **Insights**: Key insights and recommendations
- **Updates**: System updates and notifications
- **Customers**: Customer management and analytics
- **Store**: Product management and inventory
- **Discounts**: Discount codes and promotions
- **Integration**: Third-party service connections
- **Feedback**: Customer reviews and ratings
- **Settings**: User preferences and configuration
- **Help Desk**: Support and documentation

## Customization

### Adding New Pages
1. Create a new component in `src/pages/`
2. Add the route to the sidebar navigation in `src/components/Sidebar.tsx`
3. Add the route handler in `src/App.tsx`

### Theming
- Modify colors in `src/index.css` CSS variables
- Update Tailwind config in `tailwind.config.js`
- Customize component variants in individual component files

### Data
- Replace mock data in component files with real API calls
- Update types in `src/types/index.ts` as needed
- Add data fetching hooks in `src/hooks/`

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions, please contact the development team or create an issue in the repository.
