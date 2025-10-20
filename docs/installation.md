# Installation Guide

## Prerequisites

Before installing the GIS Toolkit, ensure you have:

- **Python 3.8 or higher** - Check with `python --version`
- **pip package manager** - Usually comes with Python
- **GDAL 3.0 or higher** - For geospatial data processing
- **Git** - For cloning the repository

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/ua-gist604b-f25/demo-gis-toolkit.git
cd demo-gis-toolkit
```

### 2. Create Virtual Environment (Recommended)

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Verify Installation

Test that the installation was successful:

```bash
python -c "import src.spatial_utils; print('Installation successful!')"
```

## Troubleshooting

### GDAL Installation Issues

If you encounter GDAL-related errors:

**On macOS (using Homebrew):**
```bash
brew install gdal
```

**On Ubuntu/Debian:**
```bash
sudo apt-get update
sudo apt-get install gdal-bin libgdal-dev
```

**On Windows:**
Download pre-built binaries from [GISInternals](https://www.gisinternals.com/)

### Python Version Issues

This toolkit requires Python 3.8+. Check your version:
```bash
python --version
```

If needed, install a newer version from [python.org](https://www.python.org/downloads/)

## Getting Help

If you encounter issues:
1. Check existing [Issues](https://github.com/ua-gist604b-f25/demo-gis-toolkit/issues)
2. Create a new issue with details about your problem
3. Include your Python version and operating system

## Next Steps

After installation, see the [examples](../examples/basic_usage.md) folder for usage examples.
