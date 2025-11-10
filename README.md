# Farmworker Labor Contractor Registry

A blockchain-based agricultural compliance platform for tracking labor contractor licenses, worker housing conditions, and wage payment verification with enhanced regulatory oversight and worker protection.

## Overview

The Farmworker Labor Contractor Registry provides a secure, transparent, and auditable solution for agricultural labor compliance management. Built on the Stacks blockchain using Clarity smart contracts, this platform ensures contractor accountability, worker safety, and regulatory compliance throughout the agricultural sector.

## Features

### Labor Contractor License Management
- Register and track labor contractor licenses
- License expiration and renewal tracking
- Multi-jurisdiction license management
- License status monitoring (active, suspended, revoked)
- Historical license records

### Housing Inspection System
- Document worker housing conditions
- Track inspection results and deficiencies
- Monitor corrective action completion
- Housing capacity and occupancy tracking
- Safety and health code compliance verification

### Wage Payment Verification
- Record and verify wage payments to workers
- Track payment schedules and frequencies
- Ensure minimum wage compliance
- Overtime calculation verification
- Payment dispute documentation

### Worker Safety Compliance
- Safety training verification
- Equipment and protective gear tracking
- Incident reporting and investigation
- OSHA compliance documentation
- Workers' compensation insurance verification

### Regulatory Enforcement
- Violation tracking and enforcement actions
- Citation issuance and penalty assessment
- Compliance improvement plans
- Appeal process management
- Multi-agency coordination

## Smart Contracts

### labor-contractor-monitor
The main contract that coordinates all labor compliance operations including:
- Contractor license verification and management
- Housing inspection documentation and tracking
- Wage payment verification and enforcement
- Worker safety compliance monitoring
- Regulatory violation tracking and enforcement

## Technical Architecture

### Data Structures
- **Contractors**: License information, contact details, and compliance status
- **Licenses**: License records with jurisdiction, type, and expiration dates
- **Housing Inspections**: Inspection reports with findings and follow-up
- **Wage Records**: Payment verification and compliance documentation
- **Violations**: Citations, penalties, and enforcement actions
- **Workers**: Worker safety and employment records

### Security Features
- Role-based access control (regulators, inspectors, contractors)
- Immutable compliance records for legal proceedings
- Privacy protection for worker information
- Complete audit trail for regulatory oversight
- Multi-agency access coordination

## Getting Started

### Prerequisites
- Clarinet CLI installed
- Node.js and npm (for testing)
- Stacks wallet for deployment

### Installation

```bash
# Clone the repository
git clone https://github.com/jb853535/Farmworker-labor-contractor-registry.git
cd Farmworker-labor-contractor-registry

# Install dependencies
npm install

# Check contract syntax
clarinet check

# Run tests
clarinet test
```

### Contract Deployment

```bash
# Test on local devnet
clarinet integrate

# Deploy to testnet
clarinet deploy --testnet

# Deploy to mainnet
clarinet deploy --mainnet
```

## Usage

### Initialize System
```clarity
;; Set up the registry system
(contract-call? .labor-contractor-monitor initialize-registry)
```

### Register Labor Contractor
```clarity
;; Register new contractor
(contract-call? .labor-contractor-monitor register-contractor
  'CONTRACTOR_PRINCIPAL
  "ABC Labor Services"
  "CA"
  "2024-12-31")
```

### Record Housing Inspection
```clarity
;; Document housing inspection
(contract-call? .labor-contractor-monitor record-housing-inspection
  'CONTRACTOR_PRINCIPAL
  "123 Farm Road"
  "Pass"
  "Minor repairs needed")
```

### Verify Wage Payment
```clarity
;; Record wage payment verification
(contract-call? .labor-contractor-monitor verify-wage-payment
  'CONTRACTOR_PRINCIPAL
  u50
  u25000000)
```

## Testing

Run the test suite to verify contract functionality:

```bash
# Run all tests
npm test

# Run specific test file
clarinet test tests/labor-contractor-monitor_test.ts
```

## Regulatory Compliance

This system supports compliance with:
- Migrant and Seasonal Agricultural Worker Protection Act (MSPA)
- Fair Labor Standards Act (FLSA)
- OSHA regulations for agricultural operations
- State agricultural labor laws
- Housing safety and health codes
- Wage and hour regulations

**Note**: Agricultural employers and labor contractors must ensure compliance with all applicable federal, state, and local regulations. This platform provides tools to support compliance but does not substitute for legal and regulatory expertise.

## Use Cases

### Agricultural Producers
- Verify contractor licenses before hiring
- Monitor housing and safety compliance
- Document wage payment verification
- Coordinate with regulatory agencies

### Labor Contractors
- Maintain license records
- Document compliance efforts
- Submit inspection results
- Track worker safety training

### Regulatory Agencies
- Monitor contractor compliance across jurisdictions
- Coordinate enforcement actions
- Track violation history
- Generate compliance reports

### Worker Advocacy Organizations
- Monitor housing conditions
- Verify wage payments
- Document safety concerns
- Support worker complaints

## Security Considerations

- Contractor license verification before worker placement
- Privacy protection for worker personal information
- Secure payment verification records
- Complete audit trail for legal proceedings
- Role-based access for different stakeholders
- Regular security audits recommended

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Create a Pull Request

## License

MIT License - see LICENSE file for details

## Support

For issues, questions, or contributions, please open an issue on GitHub or contact the development team.

## Roadmap

- [ ] Mobile application for field inspections
- [ ] Integration with state licensing databases
- [ ] Automated wage calculation verification
- [ ] Multi-language support for workers
- [ ] Real-time violation alerts
- [ ] Predictive compliance analytics
- [ ] Geolocation-based housing inspection tracking

## Acknowledgments

Built with Clarity smart contracts on the Stacks blockchain to ensure transparency, security, and immutability in agricultural labor compliance operations. This platform supports fair treatment of farmworkers and accountability for labor contractors.

## Worker Rights

This system is designed to support the protection of farmworker rights including:
- **Fair Wages**: Verification of minimum wage and overtime compliance
- **Safe Housing**: Inspection and monitoring of living conditions
- **Workplace Safety**: Documentation of safety training and equipment
- **Transparency**: Clear records of employment terms and conditions
- **Enforcement**: Tracking of violations and regulatory actions
