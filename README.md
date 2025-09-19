# Car Data Visualization Project

A dynamic and interactive web application for visualizing car data using D3.js. This project allows users to filter car data by make and body style, then displays the results in an animated bar chart showing the distribution of cars by year.

## Features

- **Interactive Filtering**: Filter cars by manufacturer (make) and body style
- **Dynamic Bar Chart**: Animated bar chart showing car count by year
- **Hover Details**: View detailed information about specific cars when hovering over chart bars
- **Responsive Design**: Modern, responsive UI that adapts to different screen sizes
- **Real-time Updates**: Charts update dynamically based on selected filters

## Technologies Used

- **HTML5**: Structure and markup
- **CSS3**: Styling and responsive design
- **JavaScript (ES6+)**: Application logic and data manipulation
- **D3.js v3**: Data visualization and chart creation
- **JSON**: Data storage format

## Project Structure

```
project/
├── index.html          # Main HTML file
├── car3.json          # Car data in JSON format
├── README.md          # This file
└── (additional files as needed)
```

## Data Format

The car data is stored in `car3.json` with the following structure:

```json
{
  "year": 1995,
  "make": "Acura",
  "model": "Integra",
  "body_styles": ["Sedan", "Hatchback"]
}
```

## How to Run the Project

Since this project uses `fetch()` to load JSON data, it requires an HTTP server to run properly. You cannot simply open the HTML file directly in a browser due to CORS restrictions.


```bash

# Start the server using npx
npx http-server -p 8000 -c-1
```


## Accessing the Application

After starting the server, open your web browser and navigate to:
```
http://localhost:8000
```

## How to Use

1. **Select a Make**: Choose a car manufacturer from the first dropdown menu
2. **Select Body Style**: After selecting a make, choose a body style from the second dropdown (this will be populated based on your make selection)
3. **Click Filter**: Click the "Filter" button to generate the visualization
4. **Explore the Chart**: 
   - View the bar chart showing car count by year
   - Hover over any bar to see detailed information about the cars in that year
   - The information panel will appear on the left side of the screen

## Features Explained

### Interactive Dropdowns
- The body style dropdown is dynamically populated based on the selected make
- Only valid combinations are available for selection

### Animated Bar Chart
- Bars animate upward when the chart is first drawn
- Different colors for different years
- Responsive design that adapts to screen size

### Hover Information Panel
- Displays detailed car information when hovering over chart bars
- Shows make, model, body style, and year for each matching vehicle
- Compact, scrollable design for large datasets

### Data Handling
- Robust parsing of different JSON formats for body styles
- Error handling for malformed data
- Console logging for debugging purposes

## Browser Compatibility

This project works in all modern browsers that support:
- ES6+ JavaScript features
- CSS3 features
- SVG rendering
- Fetch API

### Recommended Browsers:
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## Future Enhancements

Potential improvements could include:
- Additional filter options (year range, price, etc.)
- Different chart types (pie charts, scatter plots)
- Export functionality for charts
- Data editing capabilities
- Multiple dataset support

## License

This project is created for educational purposes as part of an Erasmus data visualization course.