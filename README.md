# Planet Project

A Node.js application that parses and analyzes data from NASA's Kepler space telescope to find habitable planets.

## Description

This project reads data from the Kepler space telescope (provided in CSV format) and filters for planets that meet specific criteria for habitability. It demonstrates file processing in Node.js using streams and the csv-parse library.

## Features

- Reads and parses CSV data using Node.js streams
- Filters planets based on scientific criteria for habitability
- Displays results in the console

## Installation

```bash
# Clone the repository
git clone <repository-url>

# Navigate to the project directory
cd planet-project

# Install dependencies
npm install
```

## Usage

```bash
node index.js
```

The program will read the Kepler data from `kepler_data.csv`, filter for habitable planets, and display the results in the console.

## Dependencies

- [csv-parse](https://www.npmjs.com/package/csv-parse): For parsing CSV data
- Node.js fs module: For file system operations

## Data Source

The data used in this project comes from NASA's Kepler space telescope mission, which was designed to survey a portion of our region of the Milky Way galaxy to discover Earth-size planets in or near the habitable zone.

## License

ISC