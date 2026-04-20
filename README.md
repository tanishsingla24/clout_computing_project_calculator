# AWS Lambda Calculator

A modern, cloud-powered calculator web application that uses AWS Lambda functions for performing mathematical operations.

## Features

- **Cloud-Powered Calculations**: All calculations are performed server-side using AWS Lambda
- **Modern UI**: Clean, responsive design with gradient backgrounds and smooth animations
- **Real-time Results**: Instant calculation results via API calls
- **Error Handling**: Comprehensive error handling for network issues and invalid inputs
- **Operations Supported**:
  - Addition
  - Subtraction
  - Multiplication
  - Division

## Architecture

- **Frontend**: HTML, CSS, JavaScript
- **Backend**: AWS Lambda (via API Gateway)
- **Deployment**: Static web hosting

## API Endpoint

The calculator uses the following API endpoint:
```
https://ex8i7yxs8h.execute-api.ap-south-1.amazonaws.com/calc
```

### Request Format
```
GET /calc?a={number}&b={number}&op={operation}
```

Where:
- `a`: First number
- `b`: Second number
- `op`: Operation (add, sub, mul, div)

### Response Format
```json
{
  "result": 8
}
```

## Usage

1. Open `index.html` in a web browser
2. Enter two numbers in the input fields
3. Select the desired operation
4. Click "Calculate" to get the result

## Files

- `index.html`: Main HTML file with calculator interface
- `style.css`: CSS styles for modern UI design
- `README.md`: This documentation file

## Technologies Used

- HTML5
- CSS3 (with gradients and animations)
- JavaScript (ES6+)
- AWS Lambda
- AWS API Gateway