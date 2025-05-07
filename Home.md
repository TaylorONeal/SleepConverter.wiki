Welcome to the SleepConverter wiki!

# Sleep Ring Converter Requirements Documentation

## File Format Requirements

### 1. CSV Structure
- **Header Row**: Time,Oxygen Level,Pulse Rate,Motion,O2 Reminder,PR Reminder
- **Data Format**:
  - Time: DD/MM/YYYY HH:mm (24-hour format)
  - Oxygen Level: Integer (70-100)
  - Pulse Rate: Integer (40-200)
  - Motion: Raw integer value from device
  - O2 Reminder: Always 0
  - PR Reminder: Always 0

### 2. File Format Specifications
- **Extension**: Must be lowercase .csv
- **Encoding**: UTF-8
- **BOM**: No UTF-8 BOM character (\uFEFF) at start of file
- **Line Endings**: Unix-style (\n), not Windows-style (\r\n)

### 3. Data Processing Requirements
- **Motion Values**:
  - Pass through raw motion values from the device
  - Do not threshold or modify motion values (e.g., don't convert to 0, 5, or 8)
  - Preserve original motion intensity

### 4. Data Validation
- **Oxygen Level (SpO2)**:
  - Valid range: 70-100
  - Invalid values should be excluded
- **Pulse Rate**:
  - Valid range: 40-200
  - Invalid values should be excluded
- **Time**:
  - Must be in correct format: DD/MM/YYYY HH:mm
  - All readings must be from the same day

## Implementation Details

### 1. CSV Generation
```javascript
// Correct way to generate CSV content
const csvContent = convertedData.map(row => row.join(',')).join('\n') + '\n';
// Create blob without BOM
const blob = new Blob([csvContent], { 
    type: 'text/csv'
});