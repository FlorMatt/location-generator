**Location Generator**

A simple desktop Java application that generates warehouse/storage location codes based on aisle name, number of pallet bays, and levels. The results are displayed in-app, ready to copy and paste into Excel, CSV, or another system.


**Features**
- User-friendly GUI (no command line needed)
- Generate locations by Aisle → Pallet Bay → Level
- Flexible level definitions (comma-separated: A,B,C or 1,2,3)
- Results are displayed in a list for easy copy/paste
- Helps quickly set up storage locations for warehouses, inventory systems, or WMS onboarding


**Example**
Input:
- Aisle Name: A
- Number of Pallet Bays: 5
- Levels: A,B,C

Output:
A-01-A
A-01-B
A-01-C
A-02-A
A-02-B
A-02-C
...
A-05-A
A-05-B
A-05-C


**How to Use**
1. Launch the application.
2. Go to the Location Generator tab.
3. Enter:
    - Aisle Name (e.g., A or PLOT02)
    - Number of Pallet Bays (e.g., 25)
    - Levels separated by commas (e.g., A,B,C or 1,2,3)
4. Click Generate.
5. Select and copy the generated codes.
6. Paste them into Excel, Google Sheets, or another tool.


**Build & Run**
Prerequisites:
- Java 21+
- Maven (or use the included Maven wrapper)

Build:
./mvnw clean package

Run:
java -jar target/location-generator.jar


**Roadmap**
- Export directly to CSV/Excel
- Allow multiple aisles in one run
- Support for custom delimiters or formatting patterns
