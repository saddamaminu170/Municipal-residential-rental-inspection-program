# Municipal Residential Rental Inspection Program

A blockchain-based housing code enforcement platform for conducting property inspections, identifying violations, and ensuring habitability standards in residential rental properties.

## Overview

This smart contract system provides municipalities with a transparent, immutable record of rental property inspections, violations, and compliance certificates. It streamlines the inspection process, tracks correction timelines, and ensures rental housing meets safety and habitability standards.

## Features

### Property Management
- Register rental properties with owner and address information
- Track property status (active, inactive, condemned)
- Maintain comprehensive property records on-chain

### Inspection Scheduling & Documentation
- Schedule property inspections with assigned inspectors
- Record inspection dates and findings
- Document violations with detailed descriptions
- Track violation severity levels (minor, major, critical)
- Link inspections to specific properties

### Violation Tracking
- Create violation records with detailed information
- Set correction deadlines for property owners
- Monitor violation status (open, corrected, pending)
- Track correction submission dates
- Maintain violation history for each property

### Compliance Certification
- Issue certificates of compliance for passing inspections
- Set certificate expiration dates
- Track certificate validity status
- Provide proof of compliance for rental licensing

### Reporting & Analytics
- Query inspections by property
- View violation history
- Check property compliance status
- Generate inspection reports

## Smart Contracts

### rental-inspection-coordinator
The main contract that coordinates all inspection activities including:
- Property registration and management
- Inspection scheduling and documentation
- Violation tracking and correction monitoring
- Certificate issuance and validation
- Compliance status reporting

## Technical Architecture

Built on the Stacks blockchain using Clarity smart contracts, this system ensures:
- **Transparency**: All inspection records are publicly verifiable
- **Immutability**: Historical records cannot be altered
- **Accountability**: Clear audit trails for all actions
- **Security**: Role-based access controls for inspectors and administrators

## Use Cases

1. **Municipal Code Enforcement**: Track and enforce housing code compliance across rental properties
2. **Landlord Compliance**: Provide landlords with clear violation records and correction timelines
3. **Tenant Protection**: Ensure rental units meet habitability standards
4. **Legal Documentation**: Maintain admissible records for enforcement proceedings
5. **Public Health & Safety**: Prevent unsafe housing conditions through systematic inspections

## Getting Started

### Prerequisites
- Clarinet installed
- Stacks blockchain wallet
- Node.js and npm

### Installation

```bash
# Clone the repository
git clone <repository-url>

# Navigate to project directory
cd Municipal-residential-rental-inspection-program

# Install dependencies
npm install

# Run tests
clarinet test

# Check contracts
clarinet check
```

## Development

### Running Tests
```bash
clarinet test
```

### Checking Contract Syntax
```bash
clarinet check
```

### Local Development
```bash
clarinet integrate
```

## Contract Functions

### Property Management
- `register-property`: Register a new rental property
- `update-property-status`: Update property active/inactive status
- `get-property`: Retrieve property information

### Inspection Operations
- `schedule-inspection`: Schedule a new inspection
- `record-inspection`: Document inspection findings
- `get-inspection`: Retrieve inspection details
- `get-property-inspections`: List all inspections for a property

### Violation Management
- `create-violation`: Document a code violation
- `update-violation-status`: Mark violation as corrected
- `get-violation`: Retrieve violation details
- `get-property-violations`: List all violations for a property

### Certification
- `issue-certificate`: Issue compliance certificate
- `get-certificate`: Retrieve certificate details
- `check-certificate-validity`: Verify if certificate is current

## Data Models

### Property
- property-id: unique identifier
- owner: principal address
- property-address: string
- registration-date: block height
- status: active/inactive

### Inspection
- inspection-id: unique identifier
- property-id: reference to property
- inspector: principal address
- inspection-date: block height
- findings: inspection results
- passed: boolean

### Violation
- violation-id: unique identifier
- property-id: reference to property
- inspection-id: reference to inspection
- description: violation details
- severity: minor/major/critical
- deadline: correction deadline
- status: open/corrected/pending

### Certificate
- certificate-id: unique identifier
- property-id: reference to property
- issue-date: block height
- expiration-date: block height
- valid: boolean

## Security Considerations

- Only authorized inspectors can record inspections
- Property owners can submit correction evidence
- Administrators control certificate issuance
- All transactions are logged immutably

## License

MIT License

## Contributing

Contributions are welcome! Please submit pull requests or open issues for bugs and feature requests.

## Support

For questions or support, please open an issue in the repository.
