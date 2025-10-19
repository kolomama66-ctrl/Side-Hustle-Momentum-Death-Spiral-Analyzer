# Side-Hustle-Momentum-Death-Spiral-Analyzer

Chronicles the journey from 'passive income empire' to 'I spent more on business cards than I made selling handmade candles'.

## Overview

The Side-Hustle-Momentum-Death-Spiral-Analyzer is a blockchain-based system built on Stacks that tracks and analyzes the lifecycle of side hustles, from initial enthusiasm to eventual reality checks. This project uses smart contracts to monitor side business ventures and provide insights into common failure patterns.

## Smart Contracts

### 1. Etsy Shop Tumbleweeed Detector (`etsy-shop-tumbleweeed-detector`)

Monitors the eerie silence of online stores launched with fanfare and abandoned after three sales to relatives.

**Features:**
- Track shop creation and initial activity
- Monitor sales frequency and customer relationships
- Detect abandonment patterns
- Generate tumbleweed alerts for inactive stores

**Key Functions:**
- `create-shop`: Register a new shop with initial metrics
- `record-sale`: Log sales with buyer relationship data
- `check-activity`: Assess current shop status
- `generate-tumbleweed-alert`: Trigger inactivity warnings

### 2. Dropshipping Dreams Reality Adjustment Protocol (`dropshipping-dreams-reality-adjustment-protocol`)

Calibrates YouTube guru promises against actual profit margins after accounting for customer service nightmares.

**Features:**
- Compare projected vs actual earnings
- Track customer service incident costs
- Monitor supplier relationship quality
- Calculate reality-adjusted profit margins

**Key Functions:**
- `set-expectations`: Record initial projections from gurus
- `log-reality`: Enter actual business performance data
- `calculate-adjustment`: Determine reality gap
- `generate-report`: Produce comprehensive analysis

## Architecture

The system uses Clarity smart contracts deployed on the Stacks blockchain to ensure transparent and immutable tracking of side hustle metrics. Each contract operates independently while providing complementary analysis capabilities.

### Data Models

**Shop Data Structure:**
- Shop ID
- Creation timestamp
- Owner principal
- Initial investment
- Sales history
- Customer demographics
- Activity status

**Dropshipping Metrics:**
- Guru promises vs reality
- Profit margins (projected vs actual)
- Customer service costs
- Supplier reliability scores
- Time investment tracking

## Getting Started

### Prerequisites

- Clarinet CLI installed
- Node.js and npm
- Stacks wallet for testing

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/kolomama66-ctrl/Side-Hustle-Momentum-Death-Spiral-Analyzer.git
   cd Side-Hustle-Momentum-Death-Spiral-Analyzer
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Run Clarinet check:
   ```bash
   clarinet check
   ```

4. Run tests:
   ```bash
   clarinet test
   ```

### Development

1. Check out to the development branch:
   ```bash
   git checkout development
   ```

2. Make your changes to the contracts in the `contracts/` directory

3. Test your changes:
   ```bash
   clarinet check
   clarinet test
   ```

4. Create a pull request when ready

## Testing

The project includes comprehensive unit tests for both smart contracts:

- **Etsy Shop Tests**: Validate shop creation, sales tracking, and tumbleweed detection
- **Dropshipping Tests**: Verify expectation vs reality calculations and reporting

Run all tests:
```bash
clarinet test
```

## Deployment

### Testnet Deployment

1. Configure your testnet settings in `settings/Testnet.toml`
2. Deploy using Clarinet:
   ```bash
   clarinet publish --testnet
   ```

### Mainnet Deployment

1. Configure your mainnet settings in `settings/Mainnet.toml`
2. Deploy using Clarinet:
   ```bash
   clarinet publish --mainnet
   ```

## Usage Examples

### Tracking an Etsy Shop

```clarity
;; Create a new shop
(contract-call? .etsy-shop-tumbleweeed-detector create-shop 
  "HandmadeCandles" 
  u500)  ;; Initial investment

;; Record a sale
(contract-call? .etsy-shop-tumbleweeed-detector record-sale 
  "HandmadeCandles" 
  u25    ;; Sale amount
  true)  ;; Is relative (buyer is family/friend)
```

### Analyzing Dropshipping Reality

```clarity
;; Set initial expectations
(contract-call? .dropshipping-dreams-reality-adjustment-protocol set-expectations
  u10000  ;; Monthly profit promise
  u2)     ;; Hours per week claimed

;; Log actual results
(contract-call? .dropshipping-dreams-reality-adjustment-protocol log-reality
  u150    ;; Actual monthly profit
  u40     ;; Actual hours per week
  u300)   ;; Customer service costs
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Run tests (`clarinet test`)
5. Commit your changes (`git commit -m 'Add amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Create a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Roadmap

- [ ] Integration with popular e-commerce platforms
- [ ] Advanced analytics dashboard
- [ ] Machine learning predictions for side hustle success
- [ ] Mobile app for tracking
- [ ] Community features for sharing experiences

## Support

For support, please open an issue in the GitHub repository or contact the maintainers.

## Acknowledgments

- Hiro Systems for the Stacks blockchain and Clarity language
- The Clarinet development team
- All the failed side hustlers who inspired this project

---

*"The road to side hustle success is paved with abandoned Etsy shops and unrealistic dropshipping dreams."*