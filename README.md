# Netflix Catalog Analytics

Power BI analysis of the Netflix catalog: 7,787 titles, content mix, countries, genres, and ratings.

## Business question
How is the catalog distributed by type, country, genre, rating, and year added?

## Dataset
- Source: public Netflix titles dataset
- 7,787 distinct titles: 5,377 movies and 2,410 TV shows
- Movie share: 69.05%; TV show share: 30.95%
- 118 known countries and 42 genres
- Average movie runtime: 99.3 minutes
- 507 titles have missing country; 10 titles have missing date added

This dataset has no viewership, revenue, or subscriber metrics.

## Report pages
- Overview: catalog KPIs, movie/TV split, titles added by year, ratings, and genres
- Country and genre analysis
- Catalog table with release year, type, rating, duration, country, and date added

## Data model
- Main table: `Netflix`
- Bridge tables: `Countries` and `Genres`
- Measures are listed in `Measures.dax`
- A title can belong to multiple countries or genres, so those counts can exceed total titles

## Preview
![Overview](Preview/01_dashboard.png)

![Country and genre](Preview/02_dashboard.png)

![Catalog](Preview/03_dashboard.png)

The preview images follow the report layout. Open the project in Power BI Desktop for the live interactive version.

## How to open
1. Install Power BI Desktop on Windows.
2. If needed, enable **Power BI Project (.pbip)** in preview features.
3. Open `Netflix.pbip`.
4. Click **Home → Refresh**.
5. Optionally save as `.pbix`.

## Author
Hamid Babayev  
Full Stack Developer & Data Analyst  
GitHub: [BabayevHemid1](https://github.com/BabayevHemid1)
