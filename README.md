# S&P 500 Earnings Watch - AI-Driven Financial News Platform

An intelligent financial news website that automatically generates and publishes stories tracking the S&P 500, providing real-time market insights powered by AI.

## Features

- 📊 **Real-time S&P 500 Tracking**: Continuous monitoring of market movements
- 🤖 **AI-Powered Story Generation**: Automatically generates compelling financial news narratives
- 📰 **Automated Publishing**: Stories published to the website in real-time
- 💡 **Smart Analysis**: AI identifies significant market events and trends
- 📱 **Responsive Design**: Works seamlessly on desktop and mobile devices
- 🔔 **Alert System**: Notifications for major market movements
- 📈 **Historical Data**: Archive of all generated stories with market context

## Project Structure

```
├── backend/                  # Python Flask API backend
│   ├── app.py              # Main application
│   ├── config.py           # Configuration settings
│   ├── models.py           # Database models
│   ├── services/
│   │   ├── market_data.py  # S&P 500 data fetching
│   │   ├── ai_writer.py    # AI story generation
│   │   └── publisher.py    # Publishing logic
│   └── requirements.txt
├── frontend/               # React/Next.js frontend
│   ├── pages/
│   ├── components/
│   ├── styles/
│   └── package.json
├── database/               # Database setup
│   └── schema.sql
└── docker-compose.yml      # Docker orchestration
```

## Tech Stack

- **Backend**: Python, Flask, SQLAlchemy
- **Frontend**: React/Next.js, TypeScript
- **Database**: PostgreSQL
- **AI**: OpenAI API (GPT-4)
- **Data Source**: Alpha Vantage / IEX Cloud
- **Deployment**: Docker, AWS/Heroku

## Getting Started

### Prerequisites
- Python 3.9+
- Node.js 16+
- PostgreSQL 12+
- API Keys: OpenAI, Alpha Vantage/IEX Cloud

### Installation

1. Clone the repository
```bash
git clone https://github.com/cooperf-creator/SP-Earnings-Watch.git
cd SP-Earnings-Watch
```

2. Set up environment variables
```bash
cp .env.example .env
# Edit .env with your API keys
```

3. Start with Docker
```bash
docker-compose up -d
```

## Configuration

See `.env.example` for all available configuration options:
- Market data provider API keys
- OpenAI API key
- Database connection string
- Publishing schedule

## Usage

The system runs automatically on a schedule:
- Market data is fetched every minute during trading hours
- Stories are generated when significant market movements are detected
- Generated stories are published automatically to the website

## API Endpoints

- `GET /api/stories` - Get recent stories
- `GET /api/stories/:id` - Get specific story
- `GET /api/market/current` - Get current S&P 500 data
- `POST /api/admin/generate` - Manually trigger story generation
- `GET /api/admin/stats` - Publishing statistics

## Development

See [DEVELOPMENT.md](DEVELOPMENT.md) for detailed development instructions.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## License

MIT License - see LICENSE file for details.

## Contact

Created by [cooperf-creator](https://github.com/cooperf-creator)
