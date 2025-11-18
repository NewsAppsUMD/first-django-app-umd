# First Django app - University of Maryland

A step-by-step guide to creating data-driven web applications with Django for journalism students.

## 🆕 Maryland Foreclosure Tracker Tutorial (2024)

**NEW:** An updated, interactive tutorial that teaches Django by building a real-world foreclosure data explorer!

**📖 [Start the tutorial: guide.md](guide.md)** | **⚡ [Quick Start](QUICKSTART.md)**

### What You'll Build
- A web application exploring Maryland foreclosure notices by zip code
- Interactive charts showing trends over time
- Data visualizations for investigative journalism
- (Optional) Interactive maps with Leaflet or SpatiaLite

### Features
- **Modern stack:** Python 3.12+, Django 5.x, uv package manager
- **GitHub Copilot integration:** Designed for AI-assisted learning
- **Decision points:** Choose your own architecture (MVT patterns, URL structures)
- **Reflection questions:** Understand *why*, not just *how*
- **Real data:** Maryland Open Data Portal API integration
- **For journalists:** Focus on data storytelling and civic tech

### Getting Started

#### Option 1: GitHub Codespace (Recommended)
1. Open this repository in a Codespace
2. Follow [QUICKSTART.md](QUICKSTART.md)
3. Work through [guide.md](guide.md) step-by-step

#### Option 2: Local Development
```bash
# Install uv package manager
curl -LsSf https://astral.sh/uv/install.sh | sh

# Follow the guide
cat guide.md
```

---

## 📚 Original Tutorial: House Office Expenditure Data

The original tutorial (still available) teaches Django fundamentals using House office expenditure data.

**Technologies:** Python 3, Django 4

**Documentation:** [first-django-app-umd.readthedocs.org/](http://first-django-app-umd.readthedocs.org/)

**Original content location:** `docs/` directory

---

## 🎯 Which Tutorial Should I Use?

| Feature | Maryland Foreclosure (NEW) | House Expenditure (Original) |
|---------|---------------------------|------------------------------|
| **Best for** | Learning with Copilot | Traditional step-by-step |
| **Python Version** | 3.12+ | 3.9+ |
| **Django Version** | 5.x | 4.0 |
| **Package Manager** | uv (modern) | pip/Pipenv |
| **Data Source** | Maryland Open Data API | CSV files |
| **Interactivity** | High (Copilot-driven) | Medium (follow-along) |
| **Visualizations** | Plotly, Leaflet maps | Basic templates |
| **Target Audience** | Journalism students | Django beginners |

**Recommendation:** Start with the **Maryland Foreclosure tutorial** ([guide.md](guide.md)) if you:
- Have access to GitHub Copilot
- Want to learn modern Python/Django practices
- Are interested in civic data and data journalism
- Prefer making design decisions as you learn

Use the **original tutorial** ([docs/](docs/)) if you:
- Prefer traditional step-by-step instructions
- Don't have GitHub Copilot
- Want to follow the exact same code examples
- Are using older Python/Django versions

---

## 📖 Resources

### Documentation
- [Full Tutorial Guide (Maryland)](guide.md)
- [Quick Start Guide](QUICKSTART.md)
- [Copilot Instructions](.github/copilot-instructions.md)
- [Original Tutorial Docs](http://first-django-app-umd.readthedocs.org/)

### Data Sources
- [Maryland Foreclosure Data](https://opendata.maryland.gov/Housing/Maryland-Notices-of-Intent-to-Foreclose-by-Zip-Cod/ftsr-vapt)
- [House Office Expenditure Data](http://www.house.gov/the-house-explained/open-government/statement-of-disbursements)

### Learning Resources
- [Django Official Docs](https://docs.djangoproject.com/)
- [Python for Journalists](https://palewi.re/docs/first-python-notebook/)
- [IRE/NICAR](https://learn.ire.org/)
- [ProPublica Data Institute](https://www.propublica.org/nerds)

---

## 🤝 Contributing

Found a bug or have a suggestion?

* **Issues:** [github.com/NewsAppsUMD/first-django-app-umd/issues/](https://github.com/NewsAppsUMD/first-django-app-umd/issues/)
* **Pull requests welcome!**

---

## 📝 License

MIT License - See [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

**Original tutorial:** Based on the Los Angeles Times Data Desk tutorials

**Maryland data:** Provided by Maryland Department of Labor, Office of Financial Regulation

**Educational approach:** Designed for University of Maryland journalism students learning technology

---

**Ready to start? Open [guide.md](guide.md) and begin building!** 🚀
