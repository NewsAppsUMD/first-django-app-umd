# Building a Maryland Foreclosure Tracker with Django

**A step-by-step tutorial for journalism students**

This guide will walk you through building a Django web application to explore and visualize Maryland foreclosure data. You'll learn how to work with real government datasets, build interactive web pages, and create data visualizations—all essential skills for modern data journalism.

## What You'll Build

By the end of this tutorial, you'll have:
- A web application showing foreclosure trends across Maryland zip codes
- Interactive pages that let users drill down into specific areas
- Charts and visualizations showing trends over time
- (Stretch goal) An interactive map showing foreclosure hotspots

## Prerequisites

- **GitHub Codespace** (recommended) or local development environment
- **GitHub Copilot** enabled in your codespace
- Basic familiarity with Python (you don't need to be an expert!)
- Curiosity about data and journalism

## The Data

You'll be working with Maryland's **Notices of Intent to Foreclose by Zip Code** dataset from the Maryland Open Data Portal. This dataset contains monthly totals of foreclosure notices filed across the state, broken down by zip code.

**Dataset URL:** https://opendata.maryland.gov/Housing/Maryland-Notices-of-Intent-to-Foreclose-by-Zip-Cod/ftsr-vapt

---

## Part 1: Setting Up Your Environment

### Step 1.1: Install uv Package Manager

First, let's install `uv`, a fast Python package manager that will help us manage our dependencies.

**In your terminal, run:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.cargo/env
```

**Verify installation:**
```bash
uv --version
```

### Step 1.2: Create a New Python Project

**Initialize a Python 3.12 project with uv:**
```bash
uv init --python 3.12
```

### Step 1.3: Install Django and Dependencies

**Now install the required packages:**
```bash
uv add django
uv add requests  # For downloading data from the API
uv add python-dateutil  # For parsing dates
```

**For mapping features (install now or later):**
```bash
# Option A: For a simple Leaflet.js integration (recommended for beginners)
uv add django-leaflet

# Option B: For advanced spatial queries with SpatiaLite (advanced users)
# uv add django  # Already installed
# Note: SpatiaLite requires additional system libraries
```

**For data visualization:**
```bash
uv add plotly  # Interactive charts
```

### Step 1.4: Verify Your Setup

**Check that Django is installed:**
```bash
uv run python -m django --version
```

You should see Django 5.x or higher.

---

## Part 2: Creating Your Django Project

### Step 2.1: Start a New Django Project

**Create a Django project named 'project':**
```bash
uv run django-admin startproject project .
```

**Important:** The `.` at the end creates the project in your current directory instead of creating an extra folder.

### Step 2.2: Create Your App

**Now create a Django app called 'foreclosures':**
```bash
cd project
uv run python manage.py startapp foreclosures
```

### Step 2.3: Register Your App

**Open `project/settings.py` and add your app to `INSTALLED_APPS`:**

Find this section:
```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
```

**Add 'foreclosures' to the list:**
```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'foreclosures',  # Add this line
]
```

---

## Part 3: Designing Your Data Models

This is where you'll make your first important design decision! How you structure your data will affect how you can analyze and present it later.

### 🤔 Design Decision #1: Data Model Structure

Before we write code, think about what information you need to track. The Maryland dataset provides:
- **ZIP code** where foreclosures are happening
- **Date** (usually month and year)
- **Count** of foreclosure notices for that month

**Choose your approach:**

#### **Option A: Simple Monthly Records (Recommended for Beginners)**
Store one record per zip code per month with the foreclosure count.

**Pros:**
- Simple to understand and query
- Matches the structure of the source data
- Easy to calculate trends

**Cons:**
- Less flexible for complex analysis
- Can't track individual foreclosure cases

#### **Option B: Time Series with Aggregations**
Store monthly data but also calculate and store rolling averages and year-over-year comparisons.

**Pros:**
- Pre-calculated metrics are faster to display
- Easier to show trends without complex queries

**Cons:**
- More complex data model
- Need to update aggregations when data changes
- Requires more storage

### 🎯 Your Task: Choose Your Model Design

**Decision:** Which approach do you want to use? (Type A or B)

---

### Step 3.1: Create Your Models with Copilot

Once you've made your decision, open `foreclosures/models.py` and use GitHub Copilot to help you write the models.

**Prompt for Copilot (for Option A):**

```python
# foreclosures/models.py
# TODO: Create a ForeclosureNotice model with these fields:
# - zip_code: 5-digit string
# - month: date field (we'll store as first day of month)
# - notice_count: integer for number of notices
# - created_at: timestamp when record was added
# Add appropriate indexes for querying by zip_code and month
# Add a Meta class with ordering by month descending
# Add a __str__ method that returns "ZIP {zip_code} - {month}"
```

**Let Copilot generate the code, then review it carefully.**

**Prompt for Copilot (for Option B):**

```python
# foreclosures/models.py
# TODO: Create a ForeclosureNotice model with these fields:
# - zip_code: 5-digit string
# - month: date field
# - notice_count: integer for number of notices
# - previous_month_count: integer (for comparison)
# - year_ago_count: integer (for year-over-year comparison)
# - rolling_3month_avg: decimal field (calculated average)
# - created_at: timestamp
# Add indexes for zip_code and month
# Add ordering by month descending
# Add __str__ method
```

### 💭 Reflection Question #1

**Before moving on, answer these questions (write your answers in comments):**

1. Why did you choose Option A or Option B?
2. What kind of questions will your data model make easy to answer?
3. What questions might be harder to answer with your chosen structure?
4. How would you modify your model if you wanted to track the actual addresses of foreclosures?

**Stop here and write your answers in a comment at the top of models.py before continuing.**

---

### Step 3.2: Create Database Tables

**Run migrations to create your database tables:**
```bash
uv run python manage.py makemigrations
uv run python manage.py migrate
```

---

## Part 4: Loading Data from the Maryland API

Now you'll download real foreclosure data from Maryland's Open Data Portal and load it into your database.

### Step 4.1: Create a Management Command

Django management commands are like special scripts that have access to your models and settings.

**Create the management command directory structure:**
```bash
mkdir -p foreclosures/management/commands
touch foreclosures/management/__init__.py
touch foreclosures/management/commands/__init__.py
```

### Step 4.2: Write the Data Loader

**Create `foreclosures/management/commands/load_foreclosure_data.py`**

Use Copilot with this prompt:

```python
# foreclosures/management/commands/load_foreclosure_data.py
# TODO: Create a Django management command that:
# 1. Fetches data from the Socrata API endpoint:
#    https://opendata.maryland.gov/resource/ftsr-vapt.json
# 2. Handles pagination (use $limit and $offset parameters)
# 3. Parses the JSON response
# 4. Creates ForeclosureNotice objects using bulk_create for efficiency
# 5. Prints progress updates
# 6. Handles errors gracefully
#
# Use requests library to fetch data
# Use dateutil.parser to parse dates
# Use Django's BaseCommand class
# Add a --limit option to limit how many records to load (useful for testing)
```

### 💭 Reflection Question #2

**Think about data integrity:**

1. What happens if you run this command twice? Will you get duplicate records?
2. How could you modify the code to update existing records instead of creating duplicates?
3. What would you do if the API is down or returns an error?
4. How would you handle missing or malformed data?

**Stop here and write your answers before continuing.**

---

### Step 4.3: Run Your Data Loader

**Test with a small sample first:**
```bash
uv run python manage.py load_foreclosure_data --limit 100
```

**If that works, load all the data:**
```bash
uv run python manage.py load_foreclosure_data
```

### Step 4.4: Verify Your Data

**Use the Django shell to explore your data:**
```bash
uv run python manage.py shell
```

**In the shell:**
```python
from foreclosures.models import ForeclosureNotice

# How many records do you have?
ForeclosureNotice.objects.count()

# What's the date range?
ForeclosureNotice.objects.earliest('month')
ForeclosureNotice.objects.latest('month')

# Which zip code has the most total foreclosures?
from django.db.models import Sum
ForeclosureNotice.objects.values('zip_code').annotate(
    total=Sum('notice_count')
).order_by('-total')[:5]
```

---

## Part 5: Setting Up URLs and Views

Now you'll create web pages to display your data.

### 🤔 Design Decision #2: URL Structure

How should users navigate your site? Here are two common patterns:

#### **Option A: Hierarchical URLs**
```
/                           # Homepage with overview
/zip/<zipcode>/            # All data for a zip code
/zip/<zipcode>/<year>/     # Data for a zip code in a specific year
```

**Pros:**
- Intuitive hierarchy
- RESTful design
- Easy to understand URLs

**Cons:**
- More URL patterns to configure
- More views to create

#### **Option B: Flat URLs with Query Parameters**
```
/                          # Homepage with overview
/zip/<zipcode>/           # Zip code detail (all years)
?year=2024                # Filter by year with parameter
```

**Pros:**
- Fewer URL patterns
- Flexible filtering
- Easy to add new filters

**Cons:**
- Less elegant URLs
- Need to handle query parameters in views

### 🎯 Your Task: Choose Your URL Structure

**Decision:** Which URL structure do you prefer? (Type A or B)

---

### Step 5.1: Create URL Patterns

**Edit `foreclosures/urls.py` (create it if it doesn't exist):**

**For Option A, prompt Copilot:**
```python
# foreclosures/urls.py
# TODO: Create URL patterns for:
# - Homepage (name='index')
# - Zip code list/search (name='zip_list')
# - Zip code detail showing all data (name='zip_detail', parameter: zip_code)
# - Zip code year detail (name='zip_year_detail', parameters: zip_code, year)
# Use path() from django.urls
```

**For Option B, prompt Copilot:**
```python
# foreclosures/urls.py
# TODO: Create URL patterns for:
# - Homepage (name='index')
# - Zip code search/list (name='zip_list')
# - Zip code detail (name='zip_detail', parameter: zip_code)
# Views will handle year filtering via query parameters
```

**Then connect your app's URLs to the main project:**

**Edit `project/urls.py`:**
```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('foreclosures.urls')),  # Add this line
]
```

---

### Step 5.2: Create Views

Now create the views that will process requests and return HTML.

### 🤔 Design Decision #3: View Architecture

#### **Option A: Function-Based Views (FBV)**
Traditional Django views using Python functions.

**Pros:**
- Simpler for beginners
- More explicit control flow
- Easier to debug

**Cons:**
- More code repetition
- Harder to extend

**Example:**
```python
def zip_detail(request, zip_code):
    notices = ForeclosureNotice.objects.filter(zip_code=zip_code)
    return render(request, 'foreclosures/zip_detail.html', {'notices': notices})
```

#### **Option B: Class-Based Views (CBV)**
Object-oriented views with built-in functionality.

**Pros:**
- Less code (Django provides defaults)
- Easy to extend with mixins
- Professional standard

**Cons:**
- More abstract (harder to learn)
- "Magic" behavior can be confusing

**Example:**
```python
class ZipDetailView(ListView):
    model = ForeclosureNotice
    template_name = 'foreclosures/zip_detail.html'

    def get_queryset(self):
        return ForeclosureNotice.objects.filter(
            zip_code=self.kwargs['zip_code']
        )
```

### 🎯 Your Task: Choose Your View Style

**Decision:** Function-based or class-based views? (Type A or B)

---

### Step 5.3: Implement Your Views

**Edit `foreclosures/views.py` and use Copilot to generate your views.**

**For Function-Based Views (Option A), prompt:**
```python
# foreclosures/views.py
# TODO: Create function-based views for:
#
# 1. index(request) - Homepage showing:
#    - Total foreclosures statewide
#    - Top 5 zip codes by total foreclosures
#    - Recent monthly trends (last 6 months)
#    - Link to zip code search
#
# 2. zip_list(request) - Search/browse zip codes:
#    - Show all zip codes with total foreclosure counts
#    - Order by total count descending
#    - Include search functionality (optional)
#
# 3. zip_detail(request, zip_code) - Detailed zip code page:
#    - Show all foreclosure data for this zip
#    - Calculate month-over-month changes
#    - Show trend direction (increasing/decreasing)
#    - Display data in a table
#
# Use Django ORM aggregations (Sum, Count, Avg)
# Use efficient queries (select_related, prefetch_related where needed)
# Handle case where zip_code doesn't exist (404)
```

**For Class-Based Views (Option B), prompt:**
```python
# foreclosures/views.py
# TODO: Create class-based views for:
#
# 1. IndexView - Homepage using TemplateView:
#    - Add context with aggregate statistics
#    - Top 5 zip codes
#    - Recent trends
#
# 2. ZipListView - Zip code list using ListView:
#    - List all zip codes with totals
#    - Order by foreclosure count
#    - Paginate results (20 per page)
#
# 3. ZipDetailView - Zip code detail using DetailView or ListView:
#    - Show monthly data for one zip code
#    - Calculate trends
#    - Handle filtering by year if implemented
#
# Use get_context_data() to add extra context
# Use get_queryset() to filter data
```

### 💭 Reflection Question #3

**Think about data presentation:**

1. What's the most important information to show on the homepage?
2. How can you make trends easy to understand for non-technical readers?
3. Should you show raw numbers, percentages, or both? Why?
4. How would you handle zip codes with very few foreclosures vs. many?

**Stop here and write your thoughts before continuing.**

---

## Part 6: Creating Templates

Templates are HTML files that Django uses to generate web pages.

### Step 6.1: Create Template Directory Structure

```bash
mkdir -p foreclosures/templates/foreclosures
```

### Step 6.2: Create a Base Template

**Create `foreclosures/templates/foreclosures/base.html`:**

Use Copilot with this prompt:
```html
<!-- foreclosures/templates/foreclosures/base.html -->
<!-- TODO: Create a base template with:
- HTML5 boilerplate
- Title block
- Bootstrap 5 CSS from CDN
- Navigation bar with links to home and zip code list
- Main content block
- Footer with data source attribution
- Responsive meta tags
-->
```

### Step 6.3: Create the Homepage Template

**Create `foreclosures/templates/foreclosures/index.html`:**

```html
<!-- foreclosures/templates/foreclosures/index.html -->
<!-- TODO: Create homepage template extending base.html with:
- Hero section explaining what this site does
- Statistics cards showing:
  - Total foreclosure notices
  - Number of zip codes affected
  - Most recent data date
- Section with top 5 zip codes (with links to detail pages)
- Call-to-action button to explore all zip codes
- Use Bootstrap cards and grid layout
-->
```

### Step 6.4: Create the Zip Code List Template

**Create `foreclosures/templates/foreclosures/zip_list.html`:**

```html
<!-- foreclosures/templates/foreclosures/zip_list.html -->
<!-- TODO: Create zip code list template with:
- Page title
- Search box (if implementing search)
- Table of zip codes with columns:
  - ZIP code (linked to detail page)
  - Total notices
  - Latest month's count
  - Trend indicator (up/down arrow)
- Use Bootstrap table styling
- Add pagination if using ListView with pagination
-->
```

### Step 6.5: Create the Zip Code Detail Template

**Create `foreclosures/templates/foreclosures/zip_detail.html`:**

```html
<!-- foreclosures/templates/foreclosures/zip_detail.html -->
<!-- TODO: Create zip code detail template with:
- ZIP code as page title
- Summary statistics card
- Monthly data table with:
  - Month/Year
  - Notice count
  - Change from previous month
  - Percentage change
- Chart container div (for Plotly chart we'll add later)
- Use Bootstrap for styling
- Format numbers with comma separators
- Use template filters for date formatting
-->
```

---

## Part 7: Adding Data Visualization

Now let's make your data come alive with interactive charts!

### Step 7.1: Create a Chart View

**Add to `foreclosures/views.py`:**

```python
# Add this view to foreclosures/views.py
# TODO: Create a view that returns JSON data for charts:
# - Function: zip_chart_data(request, zip_code)
# - Query all notices for the zip code
# - Return JsonResponse with:
#   - months: list of month labels
#   - counts: list of notice counts
#   - Handle case where zip doesn't exist
# Use Django's JsonResponse
```

**Add a URL pattern for this:**
```python
# Add to foreclosures/urls.py
# path('api/zip/<str:zip_code>/chart/', views.zip_chart_data, name='zip_chart_data'),
```

### Step 7.2: Add Plotly to Your Detail Template

**Update `foreclosures/templates/foreclosures/zip_detail.html`:**

```html
<!-- Add to the bottom of zip_detail.html, before {% endblock %} -->
<!-- TODO: Add Plotly chart:
- Include Plotly.js from CDN
- Create a <div id="chart"></div> for the chart
- Add JavaScript that:
  - Fetches data from the chart API endpoint
  - Creates a Plotly line chart
  - Shows monthly foreclosure counts over time
  - Uses appropriate title and axis labels
  - Use responsive: true for mobile
-->
```

### 💭 Reflection Question #4

**Think about data visualization choices:**

1. Why use a line chart instead of a bar chart? What does each communicate?
2. What other chart types might be useful (pie chart, stacked area, etc.)?
3. How would you show multiple zip codes on the same chart for comparison?
4. What would make the chart more accessible for colorblind users?

**Write your answers before continuing.**

---

## Part 8: Setting Up the Django Admin

The Django admin is a powerful built-in interface for managing your data.

### Step 8.1: Register Your Models

**Edit `foreclosures/admin.py`:**

```python
# foreclosures/admin.py
# TODO: Create admin configuration for ForeclosureNotice:
# - Register the model with @admin.register decorator
# - Create ForeclosureNoticeAdmin class
# - Set list_display to show: zip_code, month, notice_count, created_at
# - Add list_filter for zip_code and month
# - Add search_fields for zip_code
# - Set ordering to ['-month', 'zip_code']
# - Set list_per_page to 50
```

### Step 8.2: Create a Superuser

**Create an admin account:**
```bash
uv run python manage.py createsuperuser
```

Follow the prompts to create your username and password.

### Step 8.3: Test the Admin

**Start your development server:**
```bash
uv run python manage.py runserver
```

**Visit:** http://127.0.0.1:8000/admin/

Log in and explore your data!

---

## Part 9: STRETCH GOAL - Interactive Map

Ready for a challenge? Let's add a map showing foreclosure hotspots!

### 🤔 Design Decision #4: Mapping Approach

#### **Option A: Leaflet.js with GeoJSON (Recommended)**
Use Leaflet, a lightweight JavaScript mapping library.

**Pros:**
- No complex database setup
- Works with SQLite
- Beautiful, interactive maps
- Easy to learn

**Cons:**
- Limited spatial queries
- Client-side rendering

**Steps:**
1. Get zip code boundaries (GeoJSON)
2. Color-code by foreclosure count
3. Add popups with details

#### **Option B: GeoDjango with SpatiaLite**
Use Django's spatial database features.

**Pros:**
- Powerful spatial queries
- Server-side analysis
- Professional GIS features

**Cons:**
- Requires SpatiaLite setup
- More complex
- Steeper learning curve

### 🎯 Your Task: Choose Your Mapping Approach

**Decision:** Which mapping approach? (Type A or B or Skip for now)

---

### Step 9.1 (Option A): Leaflet Map

**First, get Maryland ZIP code boundaries:**

You can download ZIP code boundaries from:
- US Census Bureau: https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.html
- OpenDataSoft: https://public.opendatasoft.com/explore/dataset/us-zip-code-latitude-and-longitude/

**Create a new view for the map:**

```python
# Add to foreclosures/views.py
# TODO: Create map_view(request):
# - Render a template with a Leaflet map
# - Include API endpoint for GeoJSON data
#
# TODO: Create map_data(request):
# - Return GeoJSON with zip code boundaries
# - Add properties for foreclosure counts
# - Color-code based on count ranges
```

**Create the map template:**

```html
<!-- foreclosures/templates/foreclosures/map.html -->
<!-- TODO: Create map template with:
- Include Leaflet CSS and JS from CDN
- Create full-page map container
- Initialize Leaflet map centered on Maryland
- Fetch GeoJSON data from API
- Add choropleth layer colored by foreclosure count
- Add legend showing count ranges
- Add popups showing zip code and count
-->
```

### Step 9.2 (Option B): GeoDjango Map

**First, enable SpatiaLite:**

```python
# In project/settings.py
DATABASES = {
    'default': {
        'ENGINE': 'django.contrib.gis.db.backends.spatialite',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}

# Add to INSTALLED_APPS:
INSTALLED_APPS = [
    # ...
    'django.contrib.gis',
    # ...
]
```

**Update your model:**

```python
# Update foreclosures/models.py
# TODO: Add a new model ZipCodeBoundary:
# - zip_code: CharField
# - geometry: MultiPolygonField
# - Add a ForeignKey from ForeclosureNotice to ZipCodeBoundary
# Use from django.contrib.gis.db import models
```

This is advanced! Only attempt if you're comfortable with GIS concepts.

---

## Part 10: Testing and Refinement

### Step 10.1: Write Some Tests

**Create `foreclosures/tests.py`:**

```python
# foreclosures/tests.py
# TODO: Create test cases for:
# 1. Model creation and validation
# 2. View responses (status codes)
# 3. Data aggregation logic
# 4. API endpoints
# Use Django's TestCase class
# Create sample data in setUp()
```

**Run your tests:**
```bash
uv run python manage.py test
```

### Step 10.2: Add Search Functionality

**Add search to your zip code list view:**

```python
# Update the zip_list view to:
# - Accept a 'q' query parameter
# - Filter zip codes by the search term
# - Show results or "no results" message
```

### Step 10.3: Add Pagination

If you haven't already:

```python
# Add to your views
from django.core.paginator import Paginator

# In zip_list view, paginate results by 20
```

---

## Part 11: Final Touches and Deployment

### Step 11.1: Improve Your Templates

- Add better styling with custom CSS
- Add favicon
- Improve mobile responsiveness
- Add loading indicators for charts
- Add error messages for missing data

### Step 11.2: Add a README

**Create `README.md`:**

```markdown
# Maryland Foreclosure Tracker

A Django web application for exploring Maryland foreclosure notice data.

## Features
- Browse foreclosure notices by ZIP code
- View trends over time
- Interactive charts
- [If implemented] Interactive map

## Setup
[Your setup instructions]

## Data Source
Data from Maryland Open Data Portal:
https://opendata.maryland.gov/Housing/Maryland-Notices-of-Intent-to-Foreclose-by-Zip-Cod/ftsr-vapt

## Technologies
- Python 3.12
- Django 5.x
- Plotly.js
- Bootstrap 5
```

### Step 11.3: Consider Deployment

For sharing your work:

**Option 1: PythonAnywhere** (easiest)
- Free tier available
- Django-friendly
- Good documentation

**Option 2: Railway/Render** (modern)
- Free tier
- Git-based deployment
- PostgreSQL available

**Option 3: GitHub Pages + Static Export** (limited)
- Free
- Only works if you pre-generate all pages

---

## 🎓 Final Reflection Questions

Before you finish, take some time to reflect on what you've built:

### Technical Understanding
1. What are the three most important things you learned about Django?
2. How does the MTV (Model-Template-View) pattern help organize code?
3. What surprised you most about web development?

### Data Journalism
4. What story does the foreclosure data tell?
5. Which zip codes have the most foreclosures? Why might that be?
6. How could you enhance this tool for investigative reporting?
7. What other datasets could you combine with this for deeper analysis?

### Design and UX
8. What would make this application more useful for the public?
9. How would you explain foreclosure trends to a general audience?
10. What additional features would help journalists use this tool?

### Next Steps
11. What would you build next if you had more time?
12. What other civic datasets would you like to explore?
13. How could this project be part of a larger investigation?

---

## Additional Resources

### Django Documentation
- Official Tutorial: https://docs.djangoproject.com/en/stable/intro/tutorial01/
- QuerySet API: https://docs.djangoproject.com/en/stable/ref/models/querysets/
- Template Tags: https://docs.djangoproject.com/en/stable/ref/templates/builtins/

### Data Journalism
- ProPublica Data Institute: https://www.propublica.org/nerds
- IRE (Investigative Reporters & Editors): https://www.ire.org/
- The Functional Art (Alberto Cairo): http://www.thefunctionalart.com/

### Python for Journalists
- First Python Notebook: https://palewi.re/docs/first-python-notebook/
- NICAR: https://learn.ire.org/

### Mapping Resources
- Leaflet.js: https://leafletjs.com/
- Mapbox: https://www.mapbox.com/
- GeoDjango: https://docs.djangoproject.com/en/stable/ref/contrib/gis/

---

## Troubleshooting

### Common Issues

**"No module named django"**
- Make sure you're using `uv run python` to run commands
- Verify Django is installed: `uv pip list`

**"Table doesn't exist"**
- Run migrations: `uv run python manage.py migrate`

**"TemplateDoesNotExist"**
- Check your template path matches your folder structure
- Verify `foreclosures` is in `INSTALLED_APPS`

**"No such column"**
- You changed your model - run `makemigrations` and `migrate`

**Charts not showing**
- Check browser console for JavaScript errors
- Verify API endpoint is returning data
- Check that Plotly CDN is loading

**Map not displaying**
- Verify Leaflet CSS and JS are loading
- Check that GeoJSON is valid
- Look for JavaScript console errors

---

## Acknowledgments

**Data Source:** Maryland Department of Labor, Office of Financial Regulation

**Tutorial Format:** Inspired by the Los Angeles Times Data Desk tutorials

**Built by:** [Your name]

**Date:** [Date]

---

## License

This tutorial is released under the MIT License. The data is provided by the State of Maryland and subject to their terms of use.

---

## What's Next?

Congratulations on building your foreclosure tracker! Here are some ideas for extending your project:

1. **Add more data sources:**
   - Combine with census demographic data
   - Add median home prices
   - Include unemployment rates

2. **Advanced features:**
   - Email alerts for new foreclosures in specific zip codes
   - Export data to CSV
   - Comparison tool (compare multiple zip codes)
   - Year-over-year analysis

3. **Better visualization:**
   - Animated maps showing changes over time
   - Heatmaps by month
   - Correlation charts

4. **Reporting features:**
   - Automated monthly reports
   - Anomaly detection (sudden spikes)
   - Predictive trends

5. **Public engagement:**
   - Allow users to subscribe to updates
   - Add social sharing
   - Create embeddable widgets for other sites

Remember: The best projects solve real problems. Think about who would use this tool and what questions they need answered. Build for them!

Happy coding! 🚀
