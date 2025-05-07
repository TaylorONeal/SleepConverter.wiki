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

2. File Download Setup
javascript// Correct file extension setup
downloadButton.download = filename + '.csv';  // lowercase extension
3. Motion Value Processing
javascript// Correct motion value handling
let motion = 0;
if (motionIdx !== -1 && row[motionIdx]) {
    motion = Number(row[motionIdx]);  // Use raw value
}
Common Issues and Solutions
1. File Rejection Issues

Problem: undefined method 'new' for nil
Cause: Incorrect file extension case or BOM presence
Solution: Use lowercase .csv extension and no BOM

2. Data Processing Issues

Problem: Motion data not displaying correctly
Cause: Motion value thresholding or modification
Solution: Use raw motion values from device

3. File Format Issues

Problem: File not readable by Sleep HQ
Cause: Windows line endings or BOM character
Solution: Use Unix line endings and no BOM

Testing Requirements
1. File Validation Checks

Verify file extension is lowercase .csv
Check for absence of BOM character
Validate line ending format
Confirm header row matches exactly

2. Data Validation Checks

Verify time format consistency
Check SpO2 and pulse rate ranges
Confirm motion values are preserved
Ensure no empty or invalid rows

Best Practices
1. Data Preservation

Maintain original data precision
Don't modify raw values unless invalid
Preserve original motion intensity values

2. File Generation

Use standard CSV libraries when possible
Avoid adding encoding markers or BOM
Use consistent line endings

3. Error Handling

Validate data before processing
Skip invalid rows rather than modifying
Maintain data integrity