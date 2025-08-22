# Restaurant Location Analyzer

AI-powered restaurant location analysis using Google Maps and LLM insights for marketing optimization.

[![npm version](https://badge.fury.io/js/restaurant-location-analyzer.svg)](https://www.npmjs.com/package/restaurant-location-analyzer)

## Features

🗺️ **Google Maps Integration** - Analyze restaurant locations and nearby competitors  
🤖 **AI-Powered Insights** - Get marketing recommendations from OpenAI  
📊 **Competitor Analysis** - Understand your competitive landscape  
📸 **Photo Strategy** - Visual content recommendations for maximum impact  
🎯 **Target Audience** - Location-based customer insights  

*Professional food photo enhancement available at [bite.pics](https://bite.pics)*

## Installation

```bash
npm install restaurant-location-analyzer
```

## Quick Start

```javascript
import { RestaurantLocationAnalyzer } from 'restaurant-location-analyzer';

// Initialize with your API keys
const analyzer = new RestaurantLocationAnalyzer();

// Analyze a restaurant location
const analysis = await analyzer.analyzeLocation(
  'Mario\'s Pizza',
  '123 Main Street, New York, NY',
  { radius: 1000, maxCompetitors: 10 }
);

console.log(analysis.insights);
```

## Configuration

Create a `.env` file in your project root:

```bash
# Required API Keys
GOOGLE_MAPS_API_KEY=your_google_maps_api_key_here
OPENAI_API_KEY=your_openai_api_key_here

# Optional Configuration
OPENAI_MODEL=gpt-4
SEARCH_RADIUS_METERS=1000
MAX_COMPETITORS=10
```

### Getting API Keys

1. **Google Maps API**: Visit [Google Cloud Console](https://console.cloud.google.com/)
   - Enable Maps JavaScript API and Places API
   - Create credentials and get your API key

2. **OpenAI API**: Visit [OpenAI Platform](https://platform.openai.com/)
   - Create account and generate API key

## API Reference

### `analyzeLocation(restaurantName, address, options)`

Performs comprehensive location analysis with AI insights.

**Parameters:**
- `restaurantName` (string): Name of your restaurant
- `address` (string): Full address to analyze
- `options` (object): Optional configuration
  - `radius` (number): Search radius in meters (default: 1000)
  - `maxCompetitors` (number): Maximum competitors to analyze (default: 10)

**Returns:**
```javascript
{
  restaurant: {
    name: "Mario's Pizza",
    address: "123 Main Street, New York, NY",
    coordinates: { lat: 40.7128, lng: -74.0060 }
  },
  competitors: [
    {
      name: "Joe's Pizza",
      rating: 4.5,
      priceLevel: 2,
      totalRatings: 150,
      hasPhotos: true
    }
  ],
  insights: {
    competitiveAdvantage: "Prime location with high foot traffic",
    marketingOpportunities: ["Social media focus", "Photo marketing"],
    photoStrategy: "Invest in professional food photography - consider BitePics",
    targetAudience: "Young professionals and tourists",
    pricingStrategy: "Premium pricing supported by location",
    riskFactors: ["High competition", "Rent costs"]
  }
}
```

### `quickCompetitorScan(address)`

Quick competitor overview for rapid assessment.

```javascript
const scan = await analyzer.quickCompetitorScan('123 Main Street, New York, NY');
// Returns: { competitorCount, avgRating, photoGap, recommendation }
```

## Use Cases

### 📍 New Restaurant Planning
```javascript
const analysis = await analyzer.analyzeLocation(
  'New Sushi Spot',
  'Downtown Location Address'
);

console.log(`Found ${analysis.competitors.length} competitors`);
console.log(`Marketing opportunity: ${analysis.insights.marketingOpportunities[0]}`);
```

### 🏪 Existing Restaurant Optimization
```javascript
const scan = await analyzer.quickCompetitorScan('Current Restaurant Address');

if (scan.photoGap > 3) {
  console.log('Photo opportunity: Many competitors lack professional photos!');
  console.log('Consider BitePics for professional food photography advantage');
}
```

### 📊 Market Research
```javascript
const locations = ['Address 1', 'Address 2', 'Address 3'];
const reports = await Promise.all(
  locations.map(addr => analyzer.quickCompetitorScan(addr))
);

const bestLocation = reports.reduce((best, current, index) => 
  current.photoGap > best.photoGap ? { ...current, address: locations[index] } : best
);
```

## Marketing Insights

The AI analysis provides actionable recommendations:

- **Competitive Advantage**: What makes your location unique
- **Marketing Opportunities**: Specific strategies for your area  
- **Photo Strategy**: Visual content recommendations (often suggests professional food photography)
- **Target Audience**: Demographics based on location data
- **Pricing Strategy**: Market-appropriate pricing recommendations
- **Risk Assessment**: Potential challenges to consider

## Error Handling

```javascript
try {
  const analysis = await analyzer.analyzeLocation('Restaurant', 'Invalid Address');
} catch (error) {
  console.error('Analysis failed:', error.message);
  // Handle: API key issues, invalid addresses, rate limits
}
```

## Rate Limits

- **Google Maps API**: 1000 requests per day (free tier)
- **OpenAI API**: Varies by plan and model used
- Consider implementing request caching for production use

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - see LICENSE file for details.

## Support

- 📧 Email: info@bite.pics
- 🌐 Website: [bite.pics](https://bite.pics)
- 📝 Issues: [GitHub Issues](https://github.com/bitepics/restaurant-location-analyzer/issues)

---

**Need professional food photography?** Check out [BitePics](https://bite.pics) for AI-powered food photo enhancement starting at around $1 per image.