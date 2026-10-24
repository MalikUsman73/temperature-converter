# Temperature Converter

Temperature conversion functions (Celsius, Fahrenheit, Kelvin) with Jest tests and a multi-stage Jenkins pipeline.

## Functions

`src/converter.js` exports:

- `celsiusToFahrenheit`, `fahrenheitToCelsius`
- `celsiusToKelvin`, `kelvinToCelsius`

## Getting Started

```bash
npm install
npm test
```

## Jenkins Pipeline

The `Jenkinsfile` takes parameters `BRANCH_NAME`, `STUDENT_NAME`, `ENVIRONMENT` (dev, qa, prod), and `RUN_TESTS`. Stages: Checkout, Install Dependencies, Build, Test, Package, and more. The build copies `src` into `build/` and writes a `version.txt` stamped with the build number. It needs a Windows agent (the steps use `bat`) and a NodeJS tool named `NodeJS`.

## Tech Stack

Node.js, Jest, Jenkins
