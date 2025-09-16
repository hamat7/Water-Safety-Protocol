# AquaGuard: Decentralized Water Quality Monitoring & Environmental Compliance Platform

A blockchain-based infrastructure enabling real-time water quality data collection, verification, and regulatory compliance through IoT sensors, certified laboratories, and distributed governance protocols for environmental protection and public health.

## Overview

AquaGuard is a decentralized platform that leverages blockchain technology to ensure transparent, tamper-proof water quality monitoring. The system integrates IoT sensors, certified laboratories, and distributed governance to provide reliable environmental data for regulatory compliance and public health protection.

### Key Benefits

- **Transparency**: All water quality data is stored immutably on the blockchain
- **Decentralized Verification**: Multiple stakeholders can verify measurements
- **Regulatory Compliance**: Built-in safety standards and compliance reporting
- **Real-time Monitoring**: Continuous data collection from certified IoT sensors
- **Tamper-proof Records**: Blockchain ensures data integrity and prevents manipulation

## Features

### Core Functionality

- **Water Quality Monitoring**: Track comprehensive water parameters including pH, dissolved oxygen, turbidity, temperature, conductivity, and total dissolved solids
- **IoT Sensor Integration**: Certified sensor providers can submit real-time measurements
- **Laboratory Certification**: Register and manage accredited environmental testing facilities
- **Data Verification**: Multi-level verification process for measurement accuracy
- **Compliance Assessment**: Automated evaluation against environmental safety standards
- **Geographic Tracking**: Precise location-based monitoring with coordinate validation

### Administrative Features

- **Role-based Access Control**: Owner, administrators, and sensor providers with specific permissions
- **Location Management**: Create and manage water monitoring sites
- **Provider Certification**: Authorize and revoke sensor data provider access
- **Laboratory Registry**: Maintain certified environmental testing facility database

## Architecture

### Smart Contract Components

1. **Data Storage Maps**:
   - `water-quality-measurement-records`: Core measurement data storage
   - `certified-sensor-data-providers`: Authorized IoT sensor operators
   - `environmental-testing-laboratory-registry`: Accredited laboratories
   - `water-monitoring-location-registry`: Geographic monitoring sites

2. **Access Control**:
   - Contract owner with full administrative rights
   - Platform administrators with operational permissions
   - Certified sensor providers with data submission rights

3. **Validation Systems**:
   - Parameter range validation
   - Geographic coordinate validation
   - Timestamp validation
   - Water body type classification

## Installation

### Prerequisites

- Stacks blockchain development environment
- Clarity smart contract deployment tools
- Stacks wallet for transaction signing

### Deployment

1. Clone the repository
2. Deploy the smart contract to the Stacks blockchain:
   ```bash
   clarinet deploy --testnet
   ```
3. Initialize the platform:
   ```clarity
   (contract-call? .aquaguard initialize-water-monitoring-platform)
   ```

## Usage

### For Platform Administrators

#### Adding Monitoring Locations
```clarity
(contract-call? .aquaguard create-water-monitoring-location 
  "Lake Superior Station 1" 
  47000000    ;; 47.0 degrees latitude
  -91000000   ;; -91.0 degrees longitude
  "lake")
```

#### Registering Environmental Laboratories
```clarity
(contract-call? .aquaguard register-environmental-testing-facility
  "EPA Certified Lab Inc"
  "123 Environmental Way, City, State 12345")
```

#### Authorizing Sensor Providers
```clarity
(contract-call? .aquaguard authorize-sensor-data-provider 'SP1ABC123...)
```

### For Sensor Data Providers

#### Submitting Water Quality Measurements
```clarity
(contract-call? .aquaguard submit-water-quality-measurement-data
  u1          ;; monitoring location ID
  u1641234567 ;; timestamp
  u750        ;; pH 7.50
  u850        ;; dissolved oxygen 8.50 mg/L
  u50         ;; turbidity 0.50 NTU
  u2000       ;; temperature 20.00°C
  u500        ;; conductivity 500 µS/cm
  u300)       ;; TDS 300 mg/L
```

### For Data Verification

#### Verifying Measurements
```clarity
(contract-call? .aquaguard verify-submitted-water-measurement
  u1          ;; monitoring location ID
  u1641234567) ;; timestamp
```

## API Reference

### Public Functions

#### Administrative Functions

- `initialize-water-monitoring-platform()`: Initialize the platform (owner only)
- `add-platform-administrator(principal)`: Add new administrator
- `remove-platform-administrator(principal)`: Remove administrator (owner only)
- `transfer-contract-ownership(principal)`: Transfer ownership
- `renounce-ownership-to-administrators()`: Transfer to administrators

#### Location Management

- `create-water-monitoring-location(string, int, int, string)`: Create monitoring site
- `disable-water-monitoring-location(uint)`: Deactivate monitoring site

#### Provider Management

- `authorize-sensor-data-provider(principal)`: Certify sensor provider
- `revoke-sensor-provider-authorization(principal)`: Remove provider access
- `register-environmental-testing-facility(string, string)`: Register laboratory
- `deactivate-environmental-testing-facility(uint)`: Deactivate laboratory

#### Data Operations

- `submit-water-quality-measurement-data(...)`: Submit sensor measurements
- `verify-submitted-water-measurement(uint, uint)`: Verify measurement data
- `revoke-measurement-verification-status(uint, uint)`: Revoke verification

### Read-only Functions

#### Data Retrieval

- `get-water-quality-measurement-data(uint, uint)`: Get measurement record
- `get-monitoring-location-details(uint)`: Get location information
- `get-laboratory-registration-details(uint)`: Get laboratory details
- `get-platform-administrator-list()`: List administrators
- `get-contract-owner-address()`: Get owner address

#### Compliance Assessment

- `evaluate-water-safety-compliance(uint, uint)`: Check safety compliance
- `generate-water-safety-compliance-report(uint, uint)`: Generate compliance report
- `get-platform-operational-statistics()`: Get platform statistics

#### Access Control Verification

- `check-user-administrator-status(principal)`: Check admin status
- `check-contract-owner-status(principal)`: Check owner status
- `verify-administrative-access-rights(principal)`: Verify admin rights
- `verify-sensor-provider-certification(principal)`: Check provider certification

## Data Structures

### Water Quality Measurement Record
```clarity
{
  hydrogen-ion-concentration-ph: uint,           ;; pH * 100
  dissolved-oxygen-concentration-mgl: uint,      ;; Dissolved oxygen (mg/L) * 100
  water-clarity-turbidity-ntu: uint,             ;; Turbidity (NTU) * 100
  water-temperature-degree-celsius: uint,        ;; Temperature (°C) * 100
  electrical-conductivity-microsiemens: uint,    ;; Conductivity (µS/cm)
  total-dissolved-solids-concentration: uint,    ;; TDS (mg/L)
  data-verification-status: bool,
  verification-performed-by: (optional principal)
}
```

### Monitoring Location
```clarity
{
  location-descriptive-name: (string-ascii 50),
  latitude-coordinate-precise: int,              ;; Latitude * 1,000,000
  longitude-coordinate-precise: int,             ;; Longitude * 1,000,000
  water-body-type-classification: (string-ascii 20),
  monitoring-location-operational-status: bool
}
```

### Environmental Laboratory
```clarity
{
  laboratory-official-name: (string-ascii 50),
  laboratory-location-address: (string-ascii 100),
  laboratory-active-certification-status: bool
}
```

## Governance

### Roles and Permissions

1. **Contract Owner**:
   - Full administrative control
   - Can add/remove administrators
   - Can transfer ownership
   - Can revoke measurement verifications

2. **Platform Administrators**:
   - Create monitoring locations
   - Register laboratories
   - Authorize sensor providers
   - Verify measurement data

3. **Sensor Data Providers**:
   - Submit water quality measurements
   - Must be certified by administrators

### Access Control Matrix

| Function | Owner | Admin | Provider | Public |
|----------|-------|-------|----------|--------|
| Initialize Platform | ✓ | - | - | - |
| Add Administrator | ✓ | ✓ | - | - |
| Remove Administrator | ✓ | - | - | - |
| Create Location | ✓ | ✓ | - | - |
| Register Laboratory | ✓ | ✓ | - | - |
| Authorize Provider | ✓ | ✓ | - | - |
| Submit Measurement | - | - | ✓ | - |
| Verify Measurement | ✓ | ✓ | - | - |
| Read Data | ✓ | ✓ | ✓ | ✓ |

## Environmental Standards

### Water Safety Parameters

- **pH Level**: 6.5 - 8.5 (safe drinking water standard)
- **Dissolved Oxygen**: Minimum 4.0 mg/L (aquatic life support)
- **Turbidity**: Maximum 1.0 NTU (clear water standard)
- **Temperature**: Maximum 35°C (safe water temperature)

### Water Body Classifications

Supported water body types:
- River
- Lake
- Ocean
- Reservoir
- Groundwater
- Stream
- Wetland
- Estuary
- Spring
- Pond

### Geographic Constraints

- **Latitude**: -90° to 90° (stored as integers * 1,000,000 for precision)
- **Longitude**: -180° to 180° (stored as integers * 1,000,000 for precision)

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| u1 | ERR-UNAUTHORIZED-ACCESS | User lacks required permissions |
| u2 | ERR-INVALID-DATA-FORMAT | Data format validation failed |
| u3 | ERR-RECORD-NOT-FOUND | Requested record does not exist |
| u4 | ERR-ALREADY-VERIFIED | Measurement already verified |
| u5 | ERR-VALUE-OUT-OF-RANGE | Parameter value outside valid range |
| u6 | ERR-INVALID-PARAMETERS | Function parameters invalid |
| u7 | ERR-DUPLICATE-RECORD | Record already exists |
| u8 | ERR-CAPACITY-EXCEEDED | Maximum capacity reached |

## Testing

### Unit Tests

Run the test suite to verify contract functionality:
```bash
clarinet test
```

### Integration Tests

Test the complete workflow:
1. Platform initialization
2. Administrator setup
3. Location creation
4. Sensor provider certification
5. Data submission and verification
6. Compliance assessment

### Test Data Examples

```clarity
;; Test pH measurement (7.5)
(define-constant test-ph-value u750)

;; Test coordinates (Chicago: 41.8781° N, 87.6298° W)
(define-constant test-latitude 41878100)
(define-constant test-longitude -87629800)
```

## Security Considerations

### Best Practices

- All state-changing functions include proper access control
- Input validation prevents invalid data storage
- Overflow protection on arithmetic operations
- Geographic coordinate boundary validation
- Timestamp range validation

### Known Limitations

- Maximum 10 platform administrators
- Precision limited by uint arithmetic
- No automatic data expiration
- Single measurement per location per timestamp