# GitHub Copilot Cheatsheet for Django Development

This cheatsheet provides ready-to-use prompts for GitHub Copilot to help you build your Maryland Foreclosure Tracker.

## How to Use This Cheatsheet

1. **Copy a prompt** from below
2. **Paste it as a comment** in your Python file
3. **Wait for Copilot** to suggest code (or press `Ctrl+Enter`)
4. **Review the suggestion** carefully
5. **Press Tab** to accept or keep typing to modify

## 📊 Models (foreclosures/models.py)

### Basic Model Structure
```python
# TODO: Create a ForeclosureNotice model with fields:
# - zip_code: CharField(max_length=5) with database index
# - month: DateField to store first day of month
# - notice_count: PositiveIntegerField for number of notices
# - created_at: DateTimeField with auto_now_add
# Include Meta class with ordering by -month, zip_code
# Add indexes for common queries
# Implement __str__ method returning "ZIP {zip_code} - {month}"
```

### Model with Additional Statistics
```python
# TODO: Extend ForeclosureNotice model to include:
# - previous_month_count: IntegerField (nullable, default None)
# - month_over_month_change: DecimalField for percentage change
# - year_ago_count: IntegerField (nullable)
# - Add a property method is_increasing that returns True if notices went up
# - Add a method calculate_trend() that updates the change fields
```

### Model with Relationships
```python
# TODO: Create a ZipCodeInfo model that has:
# - zip_code: CharField(max_length=5, primary_key=True)
# - city: CharField(max_length=100)
# - county: CharField(max_length=100)
# - Add ForeignKey from ForeclosureNotice to ZipCodeInfo
# Use on_delete=CASCADE
```

## 🔧 Management Commands (foreclosures/management/commands/)

### Basic Data Loader
```python
# TODO: Create a Django management command that:
# 1. Imports BaseCommand from django.core.management.base
# 2. Defines Command class with help text
# 3. Implements handle() method to:
#    - Fetch JSON from https://opendata.maryland.gov/resource/ftsr-vapt.json
#    - Parse the response
#    - Loop through records and create ForeclosureNotice objects
#    - Print progress every 100 records
#    - Handle requests.RequestException errors gracefully
# Use requests library and bulk_create for efficiency
```

### Advanced Data Loader with Pagination
```python
# TODO: Create management command that:
# 1. Adds --limit argument (type=int, help text)
# 2. Adds --offset argument (type=int, default=0)
# 3. Uses pagination with Socrata API ($limit, $offset parameters)
# 4. Implements update_or_create to avoid duplicates
# 5. Uses transaction.atomic() for database safety
# 6. Prints detailed progress with counts
# 7. Includes try/except with specific error handling
```

### Data Update Command
```python
# TODO: Create a command to update existing foreclosure records:
# 1. Fetch all ForeclosureNotice records
# 2. For each record, calculate previous_month_count and year_ago_count
# 3. Calculate percentage changes
# 4. Use bulk_update() for efficiency
# 5. Add --dry-run option to preview without saving
# Print summary of updates
```

## 🌐 Views (foreclosures/views.py)

### Function-Based View - Homepage
```python
# TODO: Create index view function that:
# 1. Queries total foreclosure count using Sum aggregation
# 2. Gets top 5 zip codes by total notices (use values() and annotate())
# 3. Gets most recent 6 months of data across all zips
# 4. Calculates month-over-month trend
# 5. Passes all data to template via context dictionary
# 6. Renders 'foreclosures/index.html'
```

### Function-Based View - ZIP Code Detail
```python
# TODO: Create zip_detail view that:
# 1. Takes request and zip_code parameters
# 2. Uses get_object_or_404 to verify ZIP exists
# 3. Queries all ForeclosureNotice for this ZIP, ordered by -month
# 4. Calculates total, average, max, min notices
# 5. Determines if trend is increasing or decreasing
# 6. Passes notices and stats to template
# 7. Renders 'foreclosures/zip_detail.html'
```

### Class-Based View - ListView
```python
# TODO: Create ZipCodeListView using ListView:
# 1. Set model = ForeclosureNotice
# 2. Set template_name = 'foreclosures/zip_list.html'
# 3. Set context_object_name = 'zip_codes'
# 4. Set paginate_by = 20
# 5. Override get_queryset() to:
#    - Group by zip_code
#    - Annotate with total_notices (Sum), latest_month (Max)
#    - Order by -total_notices
# 6. Add get_context_data() to include search term if present
```

### JSON API View for Charts
```python
# TODO: Create zip_chart_data view that:
# 1. Takes request and zip_code parameters
# 2. Queries all notices for zip_code, ordered by month
# 3. Creates lists of months (formatted) and counts
# 4. Returns JsonResponse with structure:
#    {
#      'zip_code': zip_code,
#      'months': [...],
#      'counts': [...],
#      'total': total
#    }
# 5. Handles case where ZIP doesn't exist (404)
```

## 🔗 URLs (foreclosures/urls.py)

### Basic URL Configuration
```python
# TODO: Create URL patterns for foreclosures app:
# 1. Import path from django.urls, import views
# 2. Set app_name = 'foreclosures'
# 3. Define urlpatterns list with:
#    - path('', views.index, name='index')
#    - path('zip/', views.zip_list, name='zip_list')
#    - path('zip/<str:zip_code>/', views.zip_detail, name='zip_detail')
#    - path('api/zip/<str:zip_code>/chart/', views.zip_chart_data, name='zip_chart_data')
```

### URL Patterns with Class-Based Views
```python
# TODO: Create URL patterns using class-based views:
# 1. Import path from django.urls
# 2. Import all view classes from . import views
# 3. Set app_name = 'foreclosures'
# 4. Create urlpatterns with:
#    - IndexView.as_view()
#    - ZipCodeListView.as_view()
#    - ZipCodeDetailView.as_view()
# Each with appropriate path and name
```

## 🎨 Templates

### Base Template Structure
```html
<!-- TODO: Create base.html template with:
- HTML5 boilerplate (<!DOCTYPE html>, <html lang="en">)
- <head> with meta charset, viewport, Bootstrap 5 CSS CDN
- <title> block for page titles
- Navigation bar with links to home, zip list
- <main> container with {% block content %}{% endblock %}
- Footer with data source attribution
- Bootstrap 5 JS bundle from CDN
- {% block extra_js %}{% endblock %} for page-specific JavaScript
-->
```

### Homepage Template
```html
<!-- TODO: Create index.html extending base.html:
- {% extends 'foreclosures/base.html' %}
- Override title block
- Hero section with project description
- Statistics cards using Bootstrap cards:
  - Total foreclosure notices (display with comma separator)
  - Number of ZIP codes affected
  - Latest data date
- Section showing top 5 ZIP codes in a table
- Call-to-action button linking to zip_list
- Use Bootstrap grid (container, row, col-md-4)
-->
```

### Detail Page Template with Chart
```html
<!-- TODO: Create zip_detail.html extending base.html:
- Page title showing ZIP code
- Summary stats card (total, average, trend)
- Table of monthly data with columns:
  - Month (formatted as "January 2024")
  - Notice count
  - Change from previous month (with up/down indicator)
- Empty <div id="chart"></div> for Plotly chart
- In extra_js block:
  - Include Plotly.js from CDN
  - Fetch data from chart API endpoint
  - Create line chart with Plotly.newPlot()
  - Handle errors gracefully
-->
```

## 🔐 Admin (foreclosures/admin.py)

### Basic Admin Registration
```python
# TODO: Register ForeclosureNotice in admin:
# 1. Import admin from django.contrib
# 2. Import ForeclosureNotice model
# 3. Create ForeclosureNoticeAdmin class:
#    - Set list_display = ['zip_code', 'month', 'notice_count', 'created_at']
#    - Set list_filter = ['zip_code', 'month']
#    - Set search_fields = ['zip_code']
#    - Set ordering = ['-month', 'zip_code']
#    - Set date_hierarchy = 'month'
# 4. Register with @admin.register(ForeclosureNotice) decorator
```

### Advanced Admin with Custom Actions
```python
# TODO: Create admin with custom actions:
# 1. Extend ForeclosureNoticeAdmin from above
# 2. Add custom action recalculate_trends:
#    - Takes modeladmin, request, queryset parameters
#    - Loops through queryset calling calculate_trend() method
#    - Shows success message with count
#    - Set short_description for action
# 3. Add actions = [recalculate_trends] to admin class
# 4. Add readonly_fields for calculated fields
```

## 🧪 Tests (foreclosures/tests.py)

### Model Tests
```python
# TODO: Create test cases for ForeclosureNotice model:
# 1. Import TestCase from django.test, datetime from datetime
# 2. Import ForeclosureNotice model
# 3. Create ForeclosureNoticeTestCase class:
#    - setUp() method creates test instance
#    - test_str_method() verifies string representation
#    - test_zip_code_length() validates 5-digit requirement
#    - test_ordering() verifies default order by -month
# Use self.assertEqual(), self.assertTrue() assertions
```

### View Tests
```python
# TODO: Create test cases for views:
# 1. Import TestCase, Client from django.test
# 2. Import reverse from django.urls
# 3. Create ViewTestCase:
#    - setUp() creates test data and client
#    - test_index_view() checks status code 200, template used
#    - test_zip_detail_view() tests valid and invalid ZIP codes
#    - test_zip_detail_404() verifies 404 for missing ZIP
#    - test_chart_api_json() checks JSON response structure
# Use self.assertEqual(response.status_code, 200)
```

## 📈 Data Visualization

### Plotly Line Chart
```javascript
// TODO: Create Plotly line chart showing foreclosure trends:
// 1. Fetch JSON data from API endpoint using fetch()
// 2. Parse response to get months and counts arrays
// 3. Create trace object with:
//    - x: months array
//    - y: counts array
//    - type: 'scatter'
//    - mode: 'lines+markers'
//    - line: {color: '#dc3545', width: 2}
//    - marker: {size: 8}
// 4. Create layout object with title, axis labels
// 5. Call Plotly.newPlot('chart', [trace], layout, {responsive: true})
// 6. Add error handling in .catch()
```

### Plotly Bar Chart with Comparisons
```javascript
// TODO: Create Plotly bar chart comparing multiple ZIP codes:
// 1. Fetch data for each ZIP code
// 2. Create separate trace for each ZIP
// 3. Use type: 'bar'
// 4. Set barmode: 'group' in layout
// 5. Add legend
// 6. Use different colors for each ZIP
// 7. Format numbers with commas in hover text
```

## 🗺️ Mapping (Stretch Goal)

### Leaflet Map View
```python
# TODO: Create map view that:
# 1. Queries all ZIP codes with total foreclosure counts
# 2. Aggregates using Sum annotation
# 3. Creates list of dictionaries with zip, total, coordinates
# 4. Renders 'foreclosures/map.html' with data
# Note: You'll need ZIP code coordinates from external source
```

### Leaflet Map Template
```html
<!-- TODO: Create map.html with Leaflet:
- Include Leaflet CSS and JS from CDN
- Create <div id="map" style="height: 600px;"></div>
- Initialize map centered on Maryland (39.0458, -76.6413)
- Set zoom level 7
- Add OpenStreetMap tile layer
- For each ZIP code:
  - Add circle marker at coordinates
  - Set radius based on foreclosure count
  - Set color based on count (green < 50, yellow < 100, red >= 100)
  - Add popup with ZIP and count
  - Add click handler to navigate to detail page
-->
```

## 🔍 Common Django Patterns

### QuerySet Aggregation
```python
# TODO: Query to get statistics by ZIP code:
# Use ForeclosureNotice.objects.values('zip_code').annotate(
#   total=Sum('notice_count'),
#   average=Avg('notice_count'),
#   count=Count('id'),
#   latest=Max('month')
# ).order_by('-total')[:10]
```

### Filtering with Q Objects
```python
# TODO: Query foreclosures for multiple conditions:
# 1. Import Q from django.db.models
# 2. Create query with Q(zip_code='21201') | Q(zip_code='20910')
# 3. Combine with .filter(month__year=2024)
# 4. Order results by -month
```

### Date Range Filtering
```python
# TODO: Query foreclosures in date range:
# 1. Import datetime
# 2. Create start_date and end_date
# 3. Use .filter(month__range=[start_date, end_date])
# 4. Or use month__gte and month__lte for greater/less than
```

## 💡 Tips for Working with Copilot

### 1. Be Specific
❌ `# TODO: Create a view`
✅ `# TODO: Create a function-based view for ZIP code detail that takes zip_code parameter`

### 2. Break Down Complex Tasks
Instead of one big prompt, use multiple smaller ones:
```python
# TODO: Create view function for ZIP detail
def zip_detail(request, zip_code):
    # TODO: Get all foreclosure notices for this ZIP code using get_object_or_404

    # TODO: Calculate total, average, max, min notices

    # TODO: Determine trend (increasing/decreasing)

    # TODO: Render template with context
```

### 3. Specify Imports
```python
# TODO: Import necessary modules:
# - Sum, Avg, Count from django.db.models
# - get_object_or_404 from django.shortcuts
# - render from django.shortcuts
```

### 4. Reference Documentation
```python
# TODO: Create ForeclosureNotice model following Django best practices
# Reference: https://docs.djangoproject.com/en/5.0/topics/db/models/
# Include: fields, Meta class, __str__ method, indexes
```

### 5. Ask for Explanations
```python
# TODO: Explain what this query does:
# ForeclosureNotice.objects.values('zip_code').annotate(total=Sum('notice_count'))
# Then implement similar query for getting monthly totals across all ZIPs
```

## 🚨 What to Watch Out For

### Security
- Never commit API keys or secrets (use environment variables)
- Always validate user input
- Use Django's built-in protections (CSRF, XSS)
- Use `get_object_or_404()` to prevent information leakage

### Performance
- Use `select_related()` and `prefetch_related()` for relationships
- Use `bulk_create()` and `bulk_update()` for multiple records
- Add database indexes for frequently queried fields
- Paginate large result sets

### Best Practices
- Always write docstrings for functions
- Use meaningful variable names
- Include error handling (try/except)
- Write tests for critical functionality
- Keep views thin, models fat (business logic in models)

## 📚 Additional Resources

- **Django Documentation:** https://docs.djangoproject.com/
- **Copilot Documentation:** https://docs.github.com/en/copilot
- **Python Style Guide (PEP 8):** https://pep8.org/

---

**Remember:** Copilot is a tool to help you learn faster, but you should always:
1. Read and understand the code it generates
2. Test the code thoroughly
3. Modify it to fit your specific needs
4. Learn from the patterns it uses

Happy coding! 🚀
