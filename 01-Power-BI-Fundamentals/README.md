Power BI Learning Notes
Beginner-Friendly Guide to Business Intelligence and Data Analytics

Author: Rahim Kamran
Repository: Power BI Learning Notes
Purpose: To build a clear foundation in Microsoft Power BI and
understand how it is used in business intelligence and data analytics.
About This Repository
This repository contains structured, beginner-friendly notes on
Microsoft Power BI. It is designed to explain the core concepts in
simple language, connect them with practical business examples, and
provide a starting point for further learning.

The notes cover what Power BI is, who uses it, why it matters, how its
main workflow operates, its key components, and how it compares with
Excel. They also introduce common learning topics, real-world
applications, and career paths related to business intelligence.

Whether you are a student, aspiring Data Analyst, business professional,
or someone beginning a journey in data analytics, these notes can help
you understand the fundamentals.
Table of Contents
1. What Is Power BI?
2. Who Can Use Power BI?
3. Why Is Power BI Important?
4. How Does Power BI Work?
5. Main Components of Power BI
6. Power BI vs Excel
7. Topics to Learn in Power BI
8. Real-World Use Cases
9. Career Opportunities
10. Key Takeaways
11. Suggested Learning Roadmap
1. What Is Power BI?
Microsoft Power BI is a Business Intelligence (BI) and data
visualisation platform. It helps users connect to data, prepare and
analyse it, and present the results through interactive reports and
dashboards.

In simple terms, Power BI turns data into information that people can
understand and use when making decisions.
A simple example
Imagine that you run a bakery. Every day, you record information about:
- The number of items sold
- Daily revenue
- Best-selling products
- Customer orders
- Sales across different branches
Looking at separate spreadsheets can make it difficult to identify
patterns. With Power BI, you can bring this information together and
create a report showing daily sales, popular products, revenue trends,
and branch performance.

Instead of manually checking rows of data, you can explore the
information through charts, cards, filters, and other visuals.
Key features
  Feature                             What it does
  Data visualisation                  Presents information through
charts, graphs, maps, and other
visuals.

  Reports and dashboards              Helps users monitor business
performance and important metrics.

  Data modelling                      Organises tables and defines
relationships between them.

  Power Query                         Helps connect to, clean, and
transform data.

  DAX                                 Provides formulas for calculations
and analytical measures.
Natural language and AI features    Supports certain ways of exploring
data using natural-language or
AI-assisted capabilities.
In short: Power BI helps people move from raw data to useful
business insights.
2. Who Can Use Power BI?
Power BI is useful for people in different roles because many
departments work with data and reports.
  Profession or team                  How Power BI can help
  Accountants and finance teams       Analyse expenses, revenue, budgets,
and profitability.

  Marketing teams                     Track campaign performance,
customer engagement, and
conversions.

  HR managers                         Review employee information, hiring
trends, and workforce metrics.

  Business owners                     Monitor sales, business
performance, and key performance
indicators (KPIs).

  Students and Data Analysts          Practise data analysis, reporting,
and visualisation.
Freelancers and consultants         Build reports and dashboards for
clients.
You do not need to work in a technical role to benefit from Power BI.
Anyone who needs to understand data, monitor performance, or communicate
findings can use it.
3. Why Is Power BI Important?
Businesses often store information in spreadsheets, databases, and
different applications. Raw data can be difficult to read, compare, and
interpret.

Power BI helps organise this information and present it in a more
understandable way.
Common challenges and how Power BI helps
  Common challenge                    How Power BI helps
  Large spreadsheets are difficult to Interactive visuals make important
explore.                            patterns easier to identify.

  Reports take time to prepare        Refreshable reports can reduce
manually.                           repeated reporting work.

  Data is stored in different places. Power BI provides connectors to
many data sources.

  Business performance is difficult   Dashboards and reports help track
to monitor.                         KPIs.
Decision-makers need clear          Visual reports make findings easier
information.                        to communicate.
Main benefits
- Improved reporting: Build reusable reports instead of recreating
  every report manually.
- Multiple data connections: Connect to sources such as Excel, SQL
  databases, web data, and SharePoint.
- Data refresh: Refresh reports when the underlying data changes,
  subject to the source, configuration, and licensing.
- Faster understanding: Visuals can make trends, comparisons, and
  unusual results easier to spot.
- Better communication: Share insights through reports and
  supported collaboration options.
Important: Data refresh and sharing capabilities depend on the
Power BI product, licence, workspace configuration, and data source.
Real-time reporting is not automatically available for every report.

4. How Does Power BI Work?
A typical Power BI workflow can be understood through four main stages.
Step 1: Get Data
First, connect Power BI to the data you want to analyse.

Common data sources include:
- Microsoft Excel files
- SQL databases
- Web sources
- SharePoint
- Other supported databases and online services
Example: A retail business may import a sales file containing order
dates, product names, quantities, prices, and regions.
Step 2: Transform Data Using Power Query
Data is not always ready for analysis. It may contain missing values,
duplicate records, inconsistent formats, or unnecessary columns.

Power Query Editor helps prepare the data before it is loaded into the
model.

Common data-cleaning tasks include:
- Removing unnecessary columns
- Handling null or missing values
- Removing duplicate records
- Splitting or merging columns
- Changing data types and formats
- Renaming columns to make them easier to understand
Example: If a sales table contains blank product names or dates
stored as text, you can use Power Query to inspect and clean those
fields.

This stage is often described as part of the ETL process:
- Extract: Get data from a source.
- Transform: Clean and prepare the data.
- Load: Load the prepared data into the destination or model.
Step 3: Data Modelling and Relationships
After preparing the data, organise it into a useful model.

A data model can contain multiple tables. Relationships connect related
tables so that information can be analysed together.

For example:
- A Sales table may contain order details.
- A Products table may contain product names and categories.
- A Customers table may contain customer information.
Relationships allow these tables to work together in a report.

Power BI also uses Data Analysis Expressions (DAX) for calculations.

Two common DAX concepts are:
- Calculated columns: Create a value for each row in a table.
- Measures: Calculate values based on the current filter and
  report context.
For example, a measure can calculate total sales:
Total Sales = SUM(Sales[SalesAmount])
The table and column names in this example are illustrative. They must
match the names in your own data model.
Step 4: Visualise and Share
Once the data is prepared and modelled, create a report using suitable
visuals.

Common report elements include:
- Bar and column charts
- Line charts
- Pie and donut charts
- Cards and KPI visuals
- Tables and matrices
- Slicers and filters
- Maps, where appropriate
Example: A sales report could show total revenue, monthly sales
trends, sales by region, and the best-performing products.

You can publish reports to the Power BI Service and share them using the
available workspace, permission, and licensing options.

The complete workflow:

Get Data → Transform Data → Model Data → Create Reports → Publish and Share
5. Main Components of Power BI
Power BI includes different applications and services that support
report creation, sharing, and access.
  Component                           Main purpose
  Power BI Desktop                    Windows application used to connect
to data, transform it, create
models, and build reports.

  Power BI Service                    Online service used to publish,
manage, share, and collaborate on
Power BI content.

  Power BI Mobile                     Mobile applications used to view
and interact with reports and
dashboards.

  On-premises Data Gateway            Helps supported cloud services
securely access data sources hosted
within an organisation's local
network.
Power BI Report Builder             Tool for creating paginated reports
designed for structured printing
and exporting.
Understanding the components
Power BI Desktop
This is where many users begin. You can import data, use Power Query,
create relationships, write DAX calculations, and design report pages.

Power BI Service
This is the online environment where published content can be managed
and shared. Access and collaboration features depend on licensing and
permissions.

Power BI Mobile
This makes it possible to view supported reports and dashboards on a
mobile device.

On-premises Data Gateway
Organisations may use a gateway when cloud-based Power BI services need
access to supported data sources inside their local network.

Power BI Report Builder
This is useful when a report needs a precise page layout, such as an
invoice, statement, or report intended for printing.
6. Power BI vs Excel
Excel and Power BI are both useful tools, but they serve different
purposes. Excel is widely used for spreadsheets, calculations, and
flexible data work. Power BI is designed especially for data modelling,
interactive reporting, and business intelligence.
  Area                    Excel                   Power BI
  Main purpose            Spreadsheets,           Business intelligence
calculations, and data  and interactive
organisation            reporting

  Data handling           Suitable for many       Designed to work with
spreadsheet-based tasks data models and larger
analytical workloads

  Visualisation           Charts and              Interactive report
spreadsheet-based       visuals and dashboards
visuals                 

  Automation              Formulas, macros, and   Refreshable data models
other automation        and reporting workflows
options                 

  Analysis                Spreadsheet analysis    Model-based analysis,
and calculations        DAX, and interactive
filtering
Sharing                 Often shared as         Published and shared
workbook files or       through the Power BI
through supported cloud Service and its
services                permission model
Which one should you use?
Use Excel when you need to work directly with spreadsheets, perform
calculations, maintain tabular records, or carry out flexible one-off
analysis.

Use Power BI when you need to combine data, build reusable
interactive reports, analyse performance, and communicate insights to
others.

The tools can also work together. Excel can be a data source for Power
BI, so learning both is valuable for data-related roles.
7. Topics to Learn in Power BI
After understanding the fundamentals, the following topics provide a
useful learning path.
  Topic                               What you should understand
  Power BI Desktop Interface          The main views, panes, ribbon, and
report workspace.

  Power Query Editor                  Data import, cleaning,
transformation, and ETL concepts.

  DAX                                 Measures, calculated columns, and
common analytical calculations.

  Visualisations                      Choosing and formatting charts,
cards, tables, and maps.

  Filters and Slicers                 Controlling which data appears in a
report.

  Drill-through                       Moving from a summary view to a
more detailed report page.

  Dashboard Design                    Creating clear, consistent, and
useful reports.
Practical Projects                  Applying concepts to sales, HR,
finance, or marketing datasets.
Recommended learning order
1. Understand the Power BI interface.
2. Connect to Excel and other data sources.
3. Clean data using Power Query.
4. Create relationships between tables.
5. Learn basic DAX calculations.
6. Build and format report visuals.
7. Apply filters, slicers, and drill-through.
8. Complete practical projects and publish reports where appropriate.
8. Real-World Use Cases
Power BI can support analysis across many industries.
  Industry                            Example application
  Retail                              Analyse sales by region, product,
category, and time period.

  Finance                             Track income, expenses, budgets,
and financial performance.

  Healthcare                          Review suitable patient,
operational, or service data
through authorised reporting.

  Education                           Analyse student performance,
attendance, and academic trends.
Logistics                           Monitor inventory, delivery
performance, and operational
trends.
Example: Retail Sales Analysis
Imagine a retail company wants to understand its business performance.

A Power BI report could help answer questions such as:
- Which product category generates the most revenue?
- Which region has the highest sales?
- How do sales change from month to month?
- Which products have lower sales?
- How does performance compare across branches?
These insights can help managers investigate performance and make
better-informed decisions.
9. Career Opportunities
Learning Power BI can support a career in data analytics and business
intelligence.
Roles related to Power BI
  Job role                            Typical responsibilities
  Data Analyst                        Collect, clean, analyse, and
present data to support decisions.

  Power BI Developer                  Build and maintain data models,
reports, and dashboards.

  BI Consultant                       Help organisations improve
reporting and business intelligence
solutions.
Business Analyst                    Understand business requirements
and use data to support
improvements and decisions.
Skills that complement Power BI
To build a stronger profile, consider learning:
- Excel: Data organisation, formulas, and analysis.
- SQL: Retrieving and working with data in relational databases.
- Power Query: Cleaning and transforming data.
- DAX: Creating calculations and analytical measures.
- Data Visualisation: Presenting information clearly.
- Business Understanding: Connecting analysis with business
  questions.
- Communication: Explaining findings and recommendations.
Salary note
The original beginner notes mention an indicative starting salary range
of ₹4--8 LPA in India for relevant roles. This should not be treated
as a guaranteed or universal salary. Actual compensation varies by job
title, location, organisation, experience, portfolio, and technical
skills. Check current job listings and salary sources when making career
decisions.

Portfolio tip: Build practical projects, explain the business
problem, show your data-cleaning process, and include screenshots or
published report links where sharing is permitted. A project portfolio
can help demonstrate your skills to recruiters.
10. Key Takeaways
Power BI is more than a chart-making tool. It provides a workflow for
preparing data, building models, analysing information, and
communicating findings.

Remember these key points:
- Power BI helps convert raw data into useful insights.
- Power Query is used to clean and transform data.
- Data modelling connects related tables.
- DAX supports calculations and measures.
- Visualisations make analysis easier to understand.
- Power BI Service supports publishing and collaboration.
- Practical projects help develop and demonstrate your skills.
The main goal is not simply to create attractive dashboards. It is to
answer meaningful questions with data.
11. Suggested Learning Roadmap
Use this roadmap to turn the concepts in these notes into practical
skills.
- [ ] Understand Business Intelligence and Power BI fundamentals.
- [ ] Explore the Power BI Desktop interface.
- [ ] Import data from an Excel file.
- [ ] Clean and transform data using Power Query.
- [ ] Create relationships between tables.
- [ ] Practise basic DAX measures.
- [ ] Build reports using appropriate charts and visuals.
- [ ] Add slicers, filters, and drill-through.
- [ ] Create a complete sales analysis report.
- [ ] Document the project and add it to your portfolio.
Conclusion
These notes provide a starting point for learning Microsoft Power BI.
The next step is to practise each concept with real datasets and
gradually build complete reports.

Keep learning, keep experimenting, and focus on understanding the story
behind the data.
Created and maintained by Rahim Kamran
Learning Data Analytics | Business Intelligence | Power BI

If you find these notes useful, feel free to explore the repository and
use them as a learning reference.
