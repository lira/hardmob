# hardmob

A simple scraper for get promotions on hardmob.

## Description

This project is a Node.js script that scrapes the Hardmob forum to extract promotion titles and URLs. It fetches the promotions page from `https://www.hardmob.com.br/` and uses regex to parse the HTML, returning a clean list of promotion titles and their corresponding links.

## Features

- Fetches promotions from Hardmob forum
- Extracts promotion titles and URLs
- Outputs results as JSON

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/lira/hardmob.git
   cd hardmob
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

## Usage

Run the scraper:

```bash
node index.js
```

The script will fetch the promotions page and output a JSON array containing:
- `title`: The promotion title
- `url`: The full URL to the promotion

## Project Structure

```
hardmob/
├── index.js        # Main scraper script
├── package.json    # Project metadata and dependencies
├── .gitignore      # Git ignore file
└── README.md       # This file
```

## Dependencies

- `axios`: ^0.21.2 - HTTP client for making requests

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

**Fernando Lira** - [GitHub](https://github.com/lira)

## Repository

- Source: https://github.com/lira/hardmob
- Issues: https://github.com/lira/hardmob/issues