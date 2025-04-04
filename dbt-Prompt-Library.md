# dbt Prompt Library

This document contains a collection of reusable prompts organized by topic that can be used across dbt projects. These prompts are designed to help with documentation, analysis, project structure, visualization, and automation.

## 1. Documentation Generation

### Wiki Documentation Generator Prompt
```
Create comprehensive documentation for my dbt project to go into the GitHub wiki. The documentation should contain all the information that is generated with dbt docs, including:
- Project structure overview
- Source definitions and descriptions
- Model documentation (staging, intermediate, and mart models)
- Data lineage diagrams
- Test coverage information
```

### Change History Documentation Prompt
```
Create a change history document based on Git history for my dbt project. Include:
- File names affected by each change
- Change keys for easy reference
- Organization of changes by development phase
- Instructions for viewing detailed Git history
```

## 2. Data Analysis

### Source Data Analysis Prompt
```
Create dbt analysis models to analyze my source data. Include:
- Row counts and completeness metrics
- Column data type validation
- Null value analysis
- Unique value counts
- Min/max/avg/median values for numeric columns
- Date ranges for timestamp columns
- Distribution analysis for categorical fields
```

### Mart Model Analysis Prompt
```
Create dbt analysis models to analyze my mart models. Include:
- Business metrics relevant to each model
- Time series analysis for trend identification
- Customer/order/product segmentation analysis
- Relationship analysis between different entities
- Performance metrics and KPIs
```

### Data Quality Assessment Prompt
```
Create dbt tests and analyses to assess data quality in my project. Include:
- Duplicate record detection
- Referential integrity validation
- Business rule validation
- Outlier detection
- Data freshness assessment
```

## 3. Project Structure and Organization

### Project Structure Assessment Prompt
```
Analyze my dbt project structure and provide recommendations for:
- Folder organization
- Naming conventions
- Model materialization strategies
- Documentation practices
- Test coverage improvements
```

### Refactoring Strategy Prompt
```
Suggest refactoring strategies for my dbt project to improve:
- SQL modularity and reusability
- Performance optimization
- Maintenance and readability
- Documentation completeness
- Test coverage
```

## 4. Visualization and Reporting

### Dashboard Design Prompt
```
Design dashboards based on my dbt models that include:
- Key business metrics
- Trend analysis
- Comparative performance indicators
- Drill-down capabilities
- Data quality indicators
```

### Report Generation Prompt
```
Create report templates based on my dbt models for:
- Executive summaries
- Operational metrics
- Customer/product/order analysis
- Financial performance
- Data quality assessment
```

## 5. Implementation and Automation

### CI/CD Integration Prompt
```
Suggest CI/CD workflows for my dbt project that include:
- Automated testing
- Documentation generation
- Model deployment
- Data quality validation
- Performance monitoring
```

### Automation Script Prompt
```
Create automation scripts for my dbt project to:
- Generate documentation
- Run data quality checks
- Perform data analysis
- Update dashboards
- Generate reports
```

## How to Use These Prompts

1. **Customize for your project**: Replace generic terms with specific model/source names from your project
2. **Add specific requirements**: Include any specific metrics or analyses you need
3. **Combine prompts**: Mix and match sections from different prompts as needed
4. **Iterate**: Start with basic prompts and refine based on results

These prompts can serve as templates that can be reused across different dbt projects, saving time and ensuring consistency in your approach to documentation, analysis, and project management.

[Back to Home](./Home)
