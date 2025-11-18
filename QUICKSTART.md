# Quick Start Guide

Get up and running with the Maryland Foreclosure Tracker in under 5 minutes!

## Prerequisites

- **GitHub Codespace** (recommended) - or local Python 3.12+ environment
- **GitHub Copilot** enabled

## 🚀 Fast Setup

### 1. Install uv package manager
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.cargo/env
```

### 2. Initialize and install dependencies
```bash
# Initialize Python 3.12 project
uv init --python 3.12

# Install Django and other packages
uv add django requests python-dateutil plotly django-leaflet
```

### 3. Create Django project and app
```bash
# Create project (the . is important!)
uv run django-admin startproject project .

# Create foreclosures app
cd project
uv run python manage.py startapp foreclosures
```

### 4. Quick configuration

**Add to `project/settings.py` INSTALLED_APPS:**
```python
INSTALLED_APPS = [
    # ... existing apps ...
    'foreclosures',
]
```

**Create `project/urls.py` connection:**
```python
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('foreclosures.urls')),
]
```

### 5. Run migrations
```bash
uv run python manage.py migrate
```

### 6. Create admin user
```bash
uv run python manage.py createsuperuser
```

### 7. Start the server
```bash
uv run python manage.py runserver
```

**Visit:** http://127.0.0.1:8000/

---

## 📋 Common Commands Cheat Sheet

### Package Management (uv)
```bash
uv add <package>           # Install a package
uv remove <package>        # Remove a package
uv pip list                # List installed packages
uv run python <script>     # Run Python with uv environment
```

### Django Management
```bash
# Create new app
uv run python manage.py startapp <app_name>

# Database migrations
uv run python manage.py makemigrations
uv run python manage.py migrate

# Run development server
uv run python manage.py runserver

# Create admin user
uv run python manage.py createsuperuser

# Django shell (for testing queries)
uv run python manage.py shell

# Run tests
uv run python manage.py test

# Load custom data (after you create the command)
uv run python manage.py load_foreclosure_data
```

### Git
```bash
git status
git add .
git commit -m "Your message"
git push
```

---

## 📁 Project Structure

After setup, your project should look like this:

```
first-django-app-umd/
├── guide.md                    # Full tutorial (read this!)
├── QUICKSTART.md              # This file
├── .github/
│   └── copilot-instructions.md # Copilot guidance
├── project/
│   ├── manage.py              # Django CLI tool
│   ├── db.sqlite3             # Database (created after migrate)
│   ├── project/               # Project settings
│   │   ├── settings.py        # Main configuration
│   │   ├── urls.py           # URL routing
│   │   └── wsgi.py           # WSGI config
│   └── foreclosures/         # Your app
│       ├── models.py         # Database models
│       ├── views.py          # View functions/classes
│       ├── urls.py           # App URLs (you'll create)
│       ├── admin.py          # Admin config
│       ├── tests.py          # Tests
│       ├── templates/        # HTML templates (you'll create)
│       └── management/       # Custom commands (you'll create)
```

---

## 🎯 Tutorial Workflow

The **guide.md** file walks you through:

1. ✅ Setup (Python, Django, uv)
2. 📊 Design decisions (you choose your approach)
3. 🤖 Copilot prompts (copy-paste to generate code)
4. 🤔 Reflection questions (stop and think)
5. ✏️ Implementation (Copilot helps you code)
6. 🧪 Testing and verification

### How It Works

1. **Read a section** of guide.md
2. **Make a design choice** (Option A or B)
3. **Copy the Copilot prompt** from the guide
4. **Paste into your Python file** as a comment
5. **Let Copilot generate code** (press Tab to accept)
6. **Review and understand** the generated code
7. **Answer reflection questions** before moving on

---

## 🔍 Useful URLs (after server is running)

- **Homepage:** http://127.0.0.1:8000/
- **Admin:** http://127.0.0.1:8000/admin/
- **Your custom pages:**
  - ZIP code list: http://127.0.0.1:8000/zip/
  - ZIP detail: http://127.0.0.1:8000/zip/21201/

---

## 🐛 Troubleshooting

### "uv: command not found"
```bash
# Reload your shell environment
source $HOME/.cargo/env

# Or restart your terminal/codespace
```

### "No module named django"
```bash
# Make sure you're using uv run
uv run python manage.py <command>

# Not just: python manage.py <command>
```

### "Table doesn't exist" error
```bash
# Run migrations
uv run python manage.py makemigrations
uv run python manage.py migrate
```

### Port already in use
```bash
# Use a different port
uv run python manage.py runserver 8080
```

### Copilot not suggesting code
1. Make sure Copilot is enabled (check bottom right of VS Code)
2. Wait a moment after pasting the prompt
3. Try pressing `Ctrl+Space` to trigger suggestions
4. Ensure you're in a Python file (.py)

---

## 💡 Tips for Success

### Working with Copilot

1. **Read the generated code** - Don't just accept blindly
2. **Add context** - The more detailed your comments, the better suggestions
3. **Iterate** - If the first suggestion isn't right, try rephrasing
4. **Learn patterns** - Notice what works and use similar prompts

### Learning Django

1. **Read the Django docs** alongside this tutorial
2. **Use the Django shell** to experiment with queries
3. **Check the admin** to see your data
4. **Use print() statements** or Django Debug Toolbar to understand what's happening

### Data Journalism

1. **Explore the data first** - Use the Django shell to understand the dataset
2. **Ask questions** - What story does the data tell?
3. **Visualize early** - Charts help you spot patterns
4. **Think about your audience** - What would readers want to know?

---

## 📚 Next Steps

1. **Start with guide.md Part 1** - Environment setup
2. **Follow the tutorial sequentially** - Each part builds on the previous
3. **Don't skip reflection questions** - They're key to understanding
4. **Experiment** - Try your own ideas once you understand the basics
5. **Share your work** - Deploy it and show others!

---

## 🆘 Getting Help

### In Your Codespace

1. Check the **guide.md** troubleshooting section
2. Use **Django shell** to test queries: `uv run python manage.py shell`
3. Check **Django's error pages** - they're very helpful!
4. Look at **terminal output** for error messages

### Online Resources

- **Django Docs:** https://docs.djangoproject.com/
- **Django Tutorial:** https://docs.djangoproject.com/en/stable/intro/tutorial01/
- **Stack Overflow:** Search for Django-specific questions
- **GitHub Copilot Chat:** Ask Copilot to explain code

### Check Your Code

Use these commands to verify things are working:

```bash
# Check if Django is installed
uv run python -c "import django; print(django.get_version())"

# Check database tables
uv run python manage.py dbshell
# Then type: .tables
# Then type: .quit

# Check for migrations that need to be applied
uv run python manage.py showmigrations

# Validate your models
uv run python manage.py check
```

---

## 🎓 Educational Philosophy

This tutorial is designed around **learning by doing**:

- **You make decisions** about how to structure your code
- **You reflect** on trade-offs and implications
- **You write code** with Copilot's assistance
- **You understand** what you're building and why

The goal is not just to build an app, but to **understand Django, data structures, and web development** so you can build your own projects in the future.

---

## ✅ Checklist

Before starting, make sure you have:

- [ ] GitHub Codespace or local Python 3.12+ environment
- [ ] GitHub Copilot enabled
- [ ] `uv` package manager installed
- [ ] `guide.md` open in another tab
- [ ] A text editor (VS Code recommended)
- [ ] Curiosity and patience!

---

**Ready? Open guide.md and start with Part 1!** 🚀
