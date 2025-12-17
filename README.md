# Excel Pro Analytics

A browser-based Excel data processing and analysis application with AI-powered chat.

## Features

### General Features
- **Light/Dark Mode**: Toggle between light and dark themes with smooth transitions
- **Floating AI Chat**: Accessible from anywhere via floating bubble
- **Direct Cell Editing**: Double-click any cell to edit directly
- **Context Menu**: Right-click for quick actions (copy, paste, insert, delete)
- **Column Sorting**: Click headers to sort ascending, descending, or reset
- **Excel-like Filtering**: Filter columns by selecting specific values
- **Error Logging**: Comprehensive error capture for debugging

### Pipeline 1: Raw Data Processing
Transform raw, unstructured data into clean, organized formats:

- **Data Loading**: Drag-drop or file picker for Excel (.xlsx, .xls) and CSV files
- **Auto-Analysis**: Automatic detection of column types (numeric, text, date, currency)
- **Set Header Row**: Define which row contains headers for proper column names
- **Transformations**:
  - **Clean**: Trim whitespace, remove duplicates, fill blanks, remove empty rows, find & replace
  - **Calculate**: Sum, average, custom formulas with column auto-complete, percentage, growth rate
  - **Reshape**: Pivot tables, unpivot, group by, filter, sort, transpose
  - **Format**: Number formatting, currency, dates, text case, split/merge columns
- **Visualize**: Create bar, line, pie, scatter, area, radar, polar, and doughnut charts
- **Export**: Download processed data as Excel or CSV

### Pipeline 2: Structured Data Analysis
Load organized data and use AI chat for deep analytical questions:

- **Smart Data Parsing**: Automatically maps relationships between data points
- **Relationship Detection**: Understands connections like "Burger Cost 2027" relates to "Burger Cost 2026" and "Soda Cost 2027"
- **AI Chat with Local Calculations**: Ask natural language questions - the AI orchestrates local calculations for accurate answers
  - "What was the growth rate for Burger Costs from 2026 to 2027?"
  - "Which category had the highest costs in 2027?"
  - "Compare all food costs across years"
  - "What is the total stock in price?" (AI performs calculations locally)
- **Model Selection**: Choose from GPT-4o, GPT-4o Mini, GPT-4.1, GPT-4.1 Mini, GPT-5, GPT-5 Mini, GPT-5 Nano
- **Visualize**: Create charts from your structured data

## Requirements

- Modern web browser (Chrome, Firefox, Edge, Safari)
- OpenAI API key (for AI chat functionality)
- No installation required!

## Usage

1. **Open the application**: Simply double-click `index.html` to open in your browser

2. **Choose a pipeline**:
   - **Load Raw Data**: For data that needs cleaning and transformation
   - **Load Structured Data**: For organized data you want to analyze with AI

3. **Set up API Key** (for AI chat):
   - Click the "🔑 API Key" button in the header
   - Enter your OpenAI API key
   - Choose whether to save for future sessions

4. **Work with your data**:
   - Drag and drop or click to upload your Excel/CSV file
   - Use the transformation tools (Raw pipeline) or chat interface (Structured pipeline)

## Error Logging

The application includes a comprehensive error logging system:

- **Automatic capture**: All errors are logged with timestamps and stack traces
- **Action tracking**: Recent user actions are recorded for debugging
- **Export**: Click "📋 Export Log" to download a detailed JSON report
- **Persistent storage**: Error logs survive page refreshes

The error log includes:
- Error messages and stack traces
- Browser and system information
- Recent user actions
- Current application state
- Session identifiers

## Privacy & Security

- **Local processing**: All data processing happens in your browser
- **API key storage**: Your OpenAI API key can be stored locally (optional) and is only sent to OpenAI
- **No server**: The application runs entirely client-side

## Dependencies

This application uses minimal external dependencies:
- [SheetJS (xlsx.js)](https://sheetjs.com/) - For reading/writing Excel files (loaded via CDN)
- [Chart.js](https://www.chartjs.org/) - For data visualization (loaded via CDN)
- OpenAI API - For AI chat functionality (API calls only, no SDK)

## Troubleshooting

### File won't load
- Ensure the file is a valid Excel (.xlsx, .xls) or CSV file
- Check the error log for specific error messages
- Try re-saving the file in Excel

### AI chat not responding
- Verify your API key is correct
- Check your OpenAI account for available credits
- Review the error log for API-related errors

### Data looks incorrect
- Check if the first row contains headers
- Verify date formats are consistent
- Use the column analysis to understand detected data types

## License

MIT License - Free for personal and commercial use.

