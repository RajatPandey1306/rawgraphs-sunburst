# RAWGraphs Sunburst Diagram - Advanced Data Visualization

## Email
21f3001699@ds.study.iitm.ac.in

## Project Overview
This project demonstrates the creation of a professional Sunburst Diagram using RAWGraphs for organizational spending analysis. The visualization effectively communicates complex hierarchical budget data across multiple departments and expense categories.

## Visualization Details

### Data Structure
The visualization displays organizational spending breakdown with the following hierarchy:
- **Level 1 (Inner Ring)**: Departments (Sales, Operations, Marketing, IT, HR, Finance)
- **Level 2 (Outer Ring)**: Expense types within each department
- **Size**: Amount of spending (represented by area size)
- **Color**: Different departments distinguished by distinct colors

### Data Source
- **Format**: CSV
- **Rows**: 20 data entries
- **Columns**: Department, Expense Type, Amount
- **Total Categories**: 6 departments with 20+ expense entries

### Departments Included
1. **Sales** - Tools, Travel, Training, Equipment
2. **Operations** - Facilities, Supplies, Maintenance, Utilities
3. **Marketing** - Advertising, Events, Software, Content
4. **IT** - Hardware, Software Licenses, Infrastructure, Security
5. **HR** - Training, Recruitment, Payroll Systems
6. **Finance** - Audit

## Visualization Features
- Hierarchical structure showing department-to-expense relationships
- Proportional sizing based on spending amounts
- Color-coded departments for easy identification
- Clear labels for all categories
- Professional styling suitable for executive presentations

## Use Cases
- Budget analysis and cost center optimization
- Annual report presentations
- Strategic planning documents
- Board-level decision making
- Spending pattern analysis across departments

## Tools Used
- **RAWGraphs**: https://rawgraphs.io/
- **Visualization Type**: Sunburst Diagram (built on D3.js)
- **Export Format**: PNG (300-512px dimensions)

## Chart Image
![Sunburst Diagram - Organizational Spending](chart.png)

## How RAWGraphs Was Used
1. Imported CSV data with department, expense, and amount columns
2. Selected Sunburst Diagram chart type
3. Mapped data dimensions:
   - Hierarchy: Department → Expense
   - Size: Amount
   - Color: Department
4. Applied professional styling and color scheme
5. Exported as PNG for presentation use

## Repository Contents
- `README.md` - Project documentation with email
- `chart.png` - Professional Sunburst Diagram visualization

## References
- RAWGraphs Official Website: https://rawgraphs.io/
- D3.js Documentation: https://d3js.org/
- Data Visualization Best Practices: https://rawgraphs.io/learning
