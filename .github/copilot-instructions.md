# GitHub Copilot Instructions for Maryland Foreclosure Tracker

This project is a Django tutorial for journalism students learning to build data-driven web applications. When providing code suggestions:

## Context
- **Audience**: Journalism students learning technology (not developers learning journalism)
- **Framework**: Django 5.x with Python 3.12+
- **Data Source**: Maryland Open Data Portal - Foreclosure Notices by ZIP Code
- **Goal**: Build a web app to explore and visualize foreclosure trends

## Code Style Guidelines

### 1. Prioritize Clarity Over Cleverness
- Use descriptive variable names: `foreclosure_count` not `fc`
- Add comments explaining WHY, not just WHAT
- Break complex operations into smaller, named steps
- Prefer explicit over implicit

### 2. Django Best Practices
- Use Django ORM instead of raw SQL
- Follow the MVT pattern strictly (Model-View-Template)
- Use Django's built-in features (forms, authentication) when available
- Proper use of `get_object_or_404()` for safety
- Use template tags and filters appropriately

### 3. Educational Code
- Include docstrings for all functions and classes
- Add inline comments for complex logic
- Show intermediate steps in calculations
- Include example usage in comments

### 4. Data Journalism Focus
- Format numbers with thousand separators: `{:,}`
- Use meaningful date formats: `%B %Y` not `%Y-%m-%d`
- Calculate percentage changes for trends
- Provide context (e.g., "compared to last month")

### 5. Accessibility
- Include proper ARIA labels in templates
- Use semantic HTML5 elements
- Ensure color contrasts meet WCAG standards
- Provide text alternatives for charts

## Model Design Patterns

When generating models, use:
```python
class ForeclosureNotice(models.Model):
    """Represents monthly foreclosure notice counts by ZIP code."""

    zip_code = models.CharField(
        max_length=5,
        help_text="5-digit ZIP code"
    )
    month = models.DateField(
        help_text="First day of the month for this data"
    )
    notice_count = models.IntegerField(
        help_text="Number of foreclosure notices filed"
    )

    class Meta:
        ordering = ['-month', 'zip_code']
        indexes = [
            models.Index(fields=['zip_code', '-month']),
        ]

    def __str__(self):
        return f"ZIP {self.zip_code} - {self.month:%B %Y}: {self.notice_count} notices"
```

## View Patterns

### Function-Based Views
```python
def zip_detail(request, zip_code):
    """
    Display detailed foreclosure information for a specific ZIP code.

    Shows monthly counts, trends, and visualizations.
    """
    # Get all notices for this ZIP, or 404 if ZIP doesn't exist
    notices = get_object_or_404(
        ForeclosureNotice.objects.filter(zip_code=zip_code).order_by('-month')
    )

    # Calculate summary statistics
    total_notices = notices.aggregate(Sum('notice_count'))['notice_count__sum']

    context = {
        'zip_code': zip_code,
        'notices': notices,
        'total_notices': total_notices,
    }
    return render(request, 'foreclosures/zip_detail.html', context)
```

## Template Patterns

Use Bootstrap 5 for styling:
```html
{% extends 'foreclosures/base.html' %}

{% block title %}ZIP {{ zip_code }} Foreclosures{% endblock %}

{% block content %}
<div class="container mt-4">
    <h1>Foreclosure Notices: ZIP Code {{ zip_code }}</h1>

    {% if notices %}
        <div class="alert alert-info">
            <strong>{{ total_notices|floatformat:0 }}</strong> total notices since {{ notices.last.month|date:"F Y" }}
        </div>

        <table class="table table-striped">
            <thead>
                <tr>
                    <th>Month</th>
                    <th class="text-end">Notices</th>
                </tr>
            </thead>
            <tbody>
                {% for notice in notices %}
                <tr>
                    <td>{{ notice.month|date:"F Y" }}</td>
                    <td class="text-end">{{ notice.notice_count }}</td>
                </tr>
                {% endfor %}
            </tbody>
        </table>
    {% else %}
        <p class="alert alert-warning">No foreclosure data available for this ZIP code.</p>
    {% endif %}
</div>
{% endblock %}
```

## Management Command Pattern

```python
from django.core.management.base import BaseCommand
from django.db import transaction
import requests

class Command(BaseCommand):
    help = 'Load foreclosure data from Maryland Open Data Portal'

    def add_arguments(self, parser):
        parser.add_argument(
            '--limit',
            type=int,
            help='Limit number of records to load (for testing)',
        )

    def handle(self, *args, **options):
        """Execute the command."""
        self.stdout.write('Starting data load...')

        # Your implementation here

        self.stdout.write(
            self.style.SUCCESS(f'Successfully loaded {count} records')
        )
```

## API/Data Fetching Pattern

```python
import requests
from django.conf import settings

# Socrata API endpoint
API_ENDPOINT = "https://opendata.maryland.gov/resource/ftsr-vapt.json"

def fetch_foreclosure_data(limit=None, offset=0):
    """
    Fetch foreclosure data from Maryland Open Data Portal.

    Args:
        limit: Maximum number of records to fetch
        offset: Number of records to skip (for pagination)

    Returns:
        List of dictionaries with foreclosure data
    """
    params = {
        '$offset': offset,
        '$order': 'month DESC',
    }

    if limit:
        params['$limit'] = limit

    try:
        response = requests.get(API_ENDPOINT, params=params, timeout=30)
        response.raise_for_status()
        return response.json()
    except requests.RequestException as e:
        print(f"Error fetching data: {e}")
        return []
```

## Chart/Visualization Pattern

For Plotly.js integration:
```html
<div id="foreclose-chart"></div>

<script src="https://cdn.plot.ly/plotly-2.27.0.min.js"></script>
<script>
// Fetch data from Django API endpoint
fetch("{% url 'zip_chart_data' zip_code %}")
    .then(response => response.json())
    .then(data => {
        const trace = {
            x: data.months,
            y: data.counts,
            type: 'scatter',
            mode: 'lines+markers',
            name: 'Foreclosure Notices',
            line: {color: '#dc3545'}
        };

        const layout = {
            title: `Foreclosure Trends for ZIP ${data.zip_code}`,
            xaxis: {title: 'Month'},
            yaxis: {title: 'Number of Notices'},
            responsive: true
        };

        Plotly.newPlot('foreclose-chart', [trace], layout);
    })
    .catch(error => console.error('Error loading chart:', error));
</script>
```

## Common Student Mistakes to Avoid

1. **Forgetting to add apps to INSTALLED_APPS**
   - Always remind students to register new apps

2. **Not running migrations**
   - After model changes, always suggest: `makemigrations` then `migrate`

3. **Hardcoding URLs in templates**
   - Use `{% url 'view_name' %}` instead of `/foreclosures/...`

4. **Not handling missing data**
   - Always use `get_object_or_404()` or check `if queryset.exists()`

5. **SQL N+1 queries**
   - Use `select_related()` and `prefetch_related()` appropriately

6. **Not validating ZIP codes**
   - ZIP codes should be 5-digit strings, not integers (to preserve leading zeros)

## Helpful Hints to Include

When generating code, consider adding comments like:
- `# Remember: ZIP codes are strings to preserve leading zeros (e.g., "02134")`
- `# This query is optimized using select_related to avoid N+1 queries`
- `# We use get_object_or_404 to automatically return 404 if ZIP doesn't exist`
- `# Aggregation functions like Sum() need to be imported from django.db.models`

## Testing Suggestions

Always encourage testing:
```python
from django.test import TestCase
from .models import ForeclosureNotice
from datetime import date

class ForeclosureNoticeTestCase(TestCase):
    def setUp(self):
        """Create test data."""
        ForeclosureNotice.objects.create(
            zip_code="21201",
            month=date(2024, 1, 1),
            notice_count=15
        )

    def test_str_representation(self):
        """Test the string representation of the model."""
        notice = ForeclosureNotice.objects.get(zip_code="21201")
        expected = "ZIP 21201 - January 2024: 15 notices"
        self.assertEqual(str(notice), expected)
```

## Remember

- This is for LEARNING, not production deployment
- Prioritize understanding over performance optimization
- Include lots of comments and explanations
- Make code readable and followable
- Connect technical concepts to journalism use cases
