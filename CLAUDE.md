# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

graphviz2drawio is a Python CLI tool and library that converts Graphviz (dot) files to draw.io / lucid (mxGraph) XML format. The tool parses Graphviz files, renders them to SVG using PyGraphviz, then converts the SVG elements into draw.io XML format.

## Development Commands

### Running the Tool
```bash
# Run on a single file
python -m graphviz2drawio test/directed/hello.gv.txt

# Run with custom output
python -m graphviz2drawio input.dot -o output.xml

# Run with stdout
python -m graphviz2drawio input.dot --stdout
```

### Testing
```bash
# Install test dependencies
pip install -r test/requirements.txt

# Run tests
pytest

# Run tests with coverage
pytest --cov=graphviz2drawio

# Generate specs (convert test files to XML for comparison)
./generate_specs.sh test specs

# Run spec comparison tests
./test_specs.sh test specs /tmp/test_output
```

### Code Quality
```bash
# Lint with ruff
ruff check .

# Format code
ruff format .

# Type checking is configured in pyproject.toml but no explicit mypy command
```

## Architecture

The codebase follows a clear separation of concerns across three main packages:

### Core Flow (graphviz2drawio/graphviz2drawio.py:13-49)
1. Parse input into PyGraphviz AGraph object
2. Render AGraph to SVG using graphviz layout engine 
3. Parse SVG to extract nodes, edges, and clusters
4. Enrich parsed elements with original graph attributes
5. Convert to draw.io XML format via MxGraph

### models/ Package
Contains data structures and parsing logic:
- **SvgParser.py**: Core SVG parsing logic that extracts graph elements
- **Arguments.py**: CLI argument parsing
- **DotAttr.py**: Graphviz attribute handling
- **SVG.py**, **Rect.py**: Geometric data structures
- **CoordsTranslate.py**: Coordinate transformation utilities

### mx/ Package  
Handles draw.io (mxGraph) XML generation:
- **MxGraph.py**: Main XML output generator
- **Node.py**, **Edge.py**: Graph element representations
- **NodeFactory.py**, **EdgeFactory.py**: Element creation logic
- **Curve.py**, **bezier.py**: Edge curve calculations
- **Styles.py**: draw.io style mappings
- **MxConst.py**: draw.io XML constants

### Key Design Patterns
- Factory pattern for creating nodes/edges with appropriate draw.io styling
- SVG parsing extracts precise positioning from graphviz-rendered output
- Two-phase enrichment: SVG parsing for layout, then attribute application from original graph

## Development Setup

### With uv (recommended)

```bash
git clone git@github.com:hbmartin/graphviz2drawio.git
cd graphviz2drawio
uv sync --dev
source .venv/bin/activate
```

### Traditional setup

```bash
git clone git@github.com:hbmartin/graphviz2drawio.git
cd graphviz2drawio
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Key Dependencies

- **pygraphviz**: Interface to Graphviz for rendering SVG
- **svg.path**: SVG path parsing for edge curves  
- **puremagic**: File type detection

## Testing Strategy

The project uses a comprehensive test approach:
- Unit tests in test/ directory using pytest
- Spec tests that convert known good .gv.txt files and compare XML output
- Test files organized by layout algorithm (directed/, undirected/, gradient/, twopi/)