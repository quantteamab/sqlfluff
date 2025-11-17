# CLAUDE.md - SQLFluff AI Assistant Guide

**Version:** 3.5.0
**Last Updated:** 2025-11-17

This document provides AI assistants with comprehensive guidance for working with the SQLFluff codebase. It covers architecture, conventions, workflows, and key patterns to follow when contributing to the project.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Setup](#development-setup)
4. [Core Architecture](#core-architecture)
5. [Key Subsystems](#key-subsystems)
6. [Development Workflow](#development-workflow)
7. [Testing Guidelines](#testing-guidelines)
8. [Code Style & Conventions](#code-style--conventions)
9. [Common Tasks](#common-tasks)
10. [Important Files Reference](#important-files-reference)

---

## Project Overview

### What is SQLFluff?

SQLFluff is a dialect-flexible and configurable SQL linter and formatter written in Python with performance-critical components in Rust. It supports 26+ SQL dialects, handles templating (Jinja, dbt, Python), and provides auto-fixing capabilities.

**Key Metrics:**
- **Language:** Python (~84,000 LOC) + Rust (growing)
- **Dialects:** 26 SQL dialects supported
- **Rules:** 71 linting rules across 10 categories
- **Python Support:** 3.9 - 3.13
- **Architecture:** Plugin-based with clean layer separation

### Core Capabilities

1. **SQL Linting:** Analyze SQL for style violations, anti-patterns, and errors
2. **Auto-fixing:** Automatically fix most linting violations
3. **Multi-dialect:** Support for 26+ SQL dialects (ANSI, BigQuery, Snowflake, etc.)
4. **Templating:** Handle Jinja2, dbt, Python format strings, placeholders
5. **Plugin System:** Extensible via pluggy framework
6. **CLI & API:** Command-line interface and programmatic Python API

### Technology Stack

- **Core:** Python 3.9+ (setuptools)
- **Performance:** Rust (Maturin, PyO3 bindings) - optional `sqlfluffrs` package
- **CLI:** Click framework
- **Templating:** Jinja2
- **Testing:** pytest, tox
- **Type Checking:** mypy (strict mode)
- **Linting:** ruff, black
- **Plugins:** pluggy
- **CI/CD:** GitHub Actions
- **Docs:** Sphinx (ReadTheDocs)

---

## Codebase Structure

### Root Directory Layout

```
sqlfluff/
├── src/sqlfluff/          # Main Python source code
│   ├── api/               # Public API (lint, fix, parse functions)
│   ├── cli/               # Command-line interface
│   ├── core/              # Core linting engine
│   ├── dialects/          # SQL dialect implementations
│   ├── rules/             # Linting rules (10 categories)
│   └── utils/             # Utility modules
├── sqlfluffrs/            # Rust implementation (performance layer)
├── plugins/               # Plugin examples and implementations
│   ├── sqlfluff-plugin-example/      # Example rule plugin
│   └── sqlfluff-templater-dbt/       # dbt templater plugin
├── test/                  # Test suite
│   ├── fixtures/          # Test fixtures (SQL files, configs)
│   ├── api/, cli/, core/, dialects/, rules/  # Tests mirror src/
│   └── conftest.py        # Pytest configuration
├── docs/                  # Sphinx documentation
├── utils/                 # Development utilities
├── pyproject.toml         # Python package configuration
├── tox.ini                # Test environment configuration
├── Makefile               # Development shortcuts
├── Dockerfile             # Development container
└── .github/workflows/     # CI/CD pipelines
```

### Source Code Organization (`src/sqlfluff/`)

#### Core Module Structure

The `core/` module follows strict layered architecture enforced by import-linter:

```
Dependency Layers (top → bottom):
┌─────────────────────────────────────┐
│ linter/         (references all)    │
├─────────────────────────────────────┤
│ rules/          (independent)       │
├─────────────────────────────────────┤
│ parser/         (independent)       │
├─────────────────────────────────────┤
│ errors/         (utility library)   │
├─────────────────────────────────────┤
│ types/          (nearly independent)│
├─────────────────────────────────────┤
│ helpers/        (fully independent) │
└─────────────────────────────────────┘
```

**Key Rule:** Lower layers CANNOT import from higher layers. This ensures clean separation of concerns.

#### Module Responsibilities

```
src/sqlfluff/
├── core/
│   ├── config/           # Configuration loading (.sqlfluff, pyproject.toml)
│   ├── parser/           # Lexing, parsing, segment tree construction
│   │   ├── lexer.py      # Tokenization (85+ matchers)
│   │   ├── parser.py     # Parse tree construction
│   │   ├── segments/     # Segment types (BaseSegment, RawSegment, etc.)
│   │   └── grammar/      # Grammar composition (Sequence, OneOf, Delimited)
│   ├── templaters/       # Template processing (Jinja, Python, placeholder)
│   ├── linter/           # Linting engine, fix application, parallel execution
│   ├── rules/            # Rule system base classes
│   ├── dialects/         # Dialect system base classes
│   ├── plugin/           # Plugin framework (pluggy)
│   ├── errors/           # Error types
│   ├── types/            # Type definitions
│   └── helpers/          # Independent utilities
├── dialects/             # 26 SQL dialect implementations
│   ├── dialect_ansi.py   # Base ANSI dialect (all inherit from this)
│   ├── dialect_<name>.py # Dialect grammar (snowflake, bigquery, etc.)
│   └── dialect_<name>_keywords.py  # Reserved/unreserved keywords
├── rules/                # Linting rules organized by category
│   ├── aliasing/         # AL01-AL09: Alias rules
│   ├── ambiguous/        # AM01-AM07: Ambiguous syntax
│   ├── capitalisation/   # CP01-CP05: Case rules
│   ├── convention/       # CV01-CV12: Convention rules
│   ├── jinja/            # JJ01: Jinja template rules
│   ├── layout/           # LT01-LT15: Layout/spacing rules
│   ├── references/       # RF01-RF06: Reference rules
│   ├── structure/        # ST01-ST09: Structure rules
│   └── tsql/             # TS01-TS03: T-SQL specific
├── api/                  # Public API wrapper
│   ├── simple.py         # lint(), fix(), parse() functions
│   └── info.py           # list_dialects(), list_rules()
└── cli/                  # Click-based CLI
    ├── commands.py       # Main commands (lint, fix, parse, etc.)
    ├── formatters.py     # Output formatting
    └── outputstream.py   # Stream handling with colors
```

---

## Development Setup

### Prerequisites

- **Python:** 3.9 - 3.13 (3.12 recommended for development)
- **tox:** For test environment management
- **Optional:** Docker for containerized development

### Quick Start with tox

```bash
# Install tox
python3.12 -m pip install -U tox

# Create and activate virtual environment with dbt support
tox -e dbt180 --devenv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# The environment includes:
# - sqlfluff in editable mode
# - requirements_dev.txt dependencies
# - dbt-core, dbt-postgres (if dbt environment)
# - sqlfluff-plugin-example
# - sqlfluff-templater-dbt (if dbt environment)
```

### Environment Options

```bash
# Python-only environments
tox -e py      # Default Python version
tox -e py39    # Python 3.9
tox -e py313   # Python 3.13

# dbt environments (includes dbt-core + postgres plugin)
tox -e dbt170  # dbt 1.7.0
tox -e dbt180  # dbt 1.8.0 (recommended)
tox -e dbt190  # dbt 1.9.0
tox -e dbt1100 # dbt 1.10.0

# Windows users
tox -e winpy   # Use this instead of 'py'
```

### Docker Development

```bash
# Build development container
make build

# Start interactive shell
make shell

# Inside container, SQLFluff is installed in editable mode
# Git works seamlessly, dbt templater included
```

### Installing Plugins in Editable Mode

```bash
# For plugin development (already included in tox environments)
pip install -e plugins/sqlfluff-templater-dbt/.
pip install -e plugins/sqlfluff-plugin-example/.
```

---

## Core Architecture

### Architectural Principles

1. **Layered Dependencies:** Core follows strict layer separation (enforced by import-linter)
2. **Immutability:** Segments are immutable; fixes create new segments
3. **Plugin Architecture:** Extensible via pluggy hooks
4. **Lazy Loading:** Dialects and configs loaded on demand
5. **Type Safety:** Extensive type hints, strict mypy checking
6. **Performance:** Optional Rust extensions for hot paths

### Key Design Patterns

#### 1. Visitor Pattern (Segment Traversal)

Parse trees are traversed using the visitor pattern:

```python
# Rules "visit" segments via crawlers
for segment in root.recursive_crawl(target_types):
    result = rule._eval(context_for_segment)
```

#### 2. Strategy Pattern (Crawl Behaviors)

Rules use different crawl strategies:

```python
# Only evaluate at root
crawl_behaviour = RootOnlyCrawler()

# Evaluate on specific segment types
crawl_behaviour = SegmentSeekerCrawler({"select_statement", "insert_statement"})

# Evaluate on parents of specific types
crawl_behaviour = ParentOfSegmentCrawler({"column_reference"})
```

#### 3. Builder Pattern (Grammar Construction)

Grammars are built compositionally:

```python
SelectStatementSegment = Sequence(
    Ref("SelectClauseSegment"),
    Dedent,
    Delimited(
        OneOf(
            Ref("FromClauseSegment"),
            Ref("WhereClauseSegment"),
            Ref("GroupByClauseSegment"),
        ),
        delimiter=AnyNumberOf(Ref("NewlineSegment")),
    ),
)
```

#### 4. Template Method (Rule Base Class)

Rules inherit from `BaseRule` and implement `_eval()`:

```python
class BaseRule:
    """Base class for all rules."""

    def _eval(self, context: RuleContext) -> Optional[List[LintResult]]:
        """Override this method in subclasses."""
        raise NotImplementedError
```

#### 5. Plugin Pattern (Pluggy Framework)

Plugins implement hooks defined in hookspecs:

```python
# Hook specification
@hookspec
def get_rules(self) -> List[Type[BaseRule]]:
    """Return list of rule classes."""

# Plugin implementation
class MyPlugin:
    def get_rules(self):
        return [Rule_Custom_L001, Rule_Custom_L002]
```

### Data Flow

```
1. Input SQL File
   ↓
2. Templater.process()
   ↓
3. TemplatedFile (with slice mappings)
   ↓
4. Lexer.lex() → Tokens
   ↓
5. Parser.parse() → Parse Tree (Segments)
   ↓
6. Linter.lint_parsed()
   ├─ Rule._eval() for each rule
   ├─ Collect LintResults
   └─ Generate LintFixes
   ↓
7. Fix Application (if --fix)
   ├─ Apply fixes to parse tree
   ├─ Map back to source via slices
   └─ Write modified source
   ↓
8. Output (CLI formatter, JSON, YAML, etc.)
```

---

## Key Subsystems

### 1. Parser System

**Location:** `src/sqlfluff/core/parser/`

**Components:**

- **Lexer** (`lexer.py`): Tokenizes SQL strings using 85+ regex matchers
- **Parser** (`parser.py`): Constructs parse tree from tokens
- **Segments** (`segments/`): Tree nodes (BaseSegment, RawSegment, etc.)
- **Grammar** (`grammar/`): Composable grammar elements

**Key Classes:**

```python
# Base segment - all parse tree nodes inherit from this
class BaseSegment:
    """Abstract base class for all segments."""

    def recursive_crawl(self, *seg_types):
        """Recursively yield segments of specified types."""

    def get_raw(self):
        """Get raw SQL string."""

# Grammar building blocks
Sequence(*elements)           # Match elements in order
OneOf(*options)               # Match one of the options
Delimited(element, delimiter) # Match delimited list
AnyNumberOf(element)          # Match 0+ occurrences
Ref("SegmentName")           # Reference to another segment
```

**Lexer Matchers:**

```python
# From dialect_ansi.py
RegexLexer("whitespace", r"[^\S\r\n]+", WhitespaceSegment)
RegexLexer("inline_comment", r"(--|#)[^\n]*", CommentSegment)
RegexLexer("numeric_literal", r"\d+(\.\d+)?([eE][+-]?\d+)?", NumericLiteralSegment)
StringLexer("select_keyword", "SELECT", KeywordSegment)
```

### 2. Dialect System

**Location:** `src/sqlfluff/dialects/`

**Architecture:**

- All dialects inherit from ANSI (`dialect_ansi.py`)
- Dialects are copied and patched using `copy_as()` pattern
- Keywords defined in separate `*_keywords.py` files

**Dialect Structure:**

```python
# Example: Snowflake dialect
from sqlfluff.core.dialects import load_raw_dialect

ansi_dialect = load_raw_dialect("ansi")
snowflake_dialect = ansi_dialect.copy_as("snowflake")

# Patch existing lexer matchers
snowflake_dialect.patch_lexer_matchers([
    RegexLexer("identifier", new_regex, ...)
])

# Insert new matchers
snowflake_dialect.insert_lexer_matchers([
    StringLexer("warehouse_keyword", "WAREHOUSE", KeywordSegment)
], before="naked_identifier")

# Add/replace grammar segments
snowflake_dialect.replace(
    SelectStatementSegment=Sequence(...)
)

# Update keyword sets
snowflake_dialect.sets("reserved_keywords").update([
    "WAREHOUSE", "TASK", "STREAM"
])
```

**Supported Dialects (26):**

ANSI, Athena, BigQuery, ClickHouse, Databricks, DB2, Doris, DuckDB, Exasol, FlinkSQL, Greenplum, Hive, Impala, MariaDB, Materialize, MySQL, Oracle, PostgreSQL, Redshift, Snowflake, SOQL, SparkSQL, SQLite, StarRocks, Teradata, T-SQL, Trino, Vertica

### 3. Rule System

**Location:** `src/sqlfluff/rules/`

**Rule Structure:**

```python
class Rule_LT01(BaseRule):
    """Inappropriate Spacing."""

    # Metadata
    name = "layout.spacing"              # Rule identifier
    aliases = ("L001", "L005", "L039")   # Legacy codes
    groups = ("all", "core", "layout")   # Rule groups

    # Configuration
    config_keywords = ["max_line_length"]

    # Behavior
    crawl_behaviour = RootOnlyCrawler()
    is_fix_compatible = True

    # Implementation
    def _eval(self, context: RuleContext) -> Optional[List[LintResult]]:
        """Evaluate the rule."""
        # Check for violations
        if violation_detected:
            return [
                LintResult(
                    anchor=segment,
                    description="Expected only single space",
                    fixes=[LintFix.delete(extra_space)],
                )
            ]
        return None
```

**RuleContext:**

```python
@dataclass
class RuleContext:
    segment: BaseSegment           # Current segment being evaluated
    parent_stack: List[BaseSegment]  # Stack of parent segments
    siblings_pre: List[BaseSegment]  # Previous siblings
    siblings_post: List[BaseSegment] # Following siblings
    config: FluffConfig            # User configuration
    dialect: Dialect               # Current SQL dialect
    templated_file: TemplatedFile  # Template info (if templated)
```

**LintFix Types:**

```python
# Delete a segment
LintFix.delete(segment)

# Replace segment with new segments
LintFix.replace(old_segment, [new_segment1, new_segment2])

# Insert before anchor
LintFix.create_before(anchor, [new_segment])

# Insert after anchor
LintFix.create_after(anchor, [new_segment])
```

**Rule Categories:**

- **AL (Aliasing):** AL01-AL09
- **AM (Ambiguous):** AM01-AM07
- **CP (Capitalisation):** CP01-CP05
- **CV (Convention):** CV01-CV12
- **JJ (Jinja):** JJ01
- **LT (Layout):** LT01-LT15
- **RF (References):** RF01-RF06
- **ST (Structure):** ST01-ST09
- **TS (TSQL):** TS01-TS03

### 4. Templating System

**Location:** `src/sqlfluff/core/templaters/`

**Templater Types:**

1. **Raw** - No templating (pass-through)
2. **Jinja** - Jinja2 templating with dbt built-ins
3. **dbt** - Full dbt compilation (plugin)
4. **Python** - Python format strings (`{var}`)
5. **Placeholder** - SQL placeholders (`:param`, `?`, `%s`)

**Template Processing:**

```python
class TemplatedFile(NamedTuple):
    source_str: str                        # Original SQL
    templated_str: str                     # Rendered SQL
    fname: str                             # Filename
    sliced_file: List[TemplatedFileSlice]  # Slice mappings
    raw_sliced: List[RawFileSlice]         # Template elements
```

**Critical Concept: Slice Mapping**

Slice mappings track the relationship between:
- Source positions (original template)
- Templated positions (rendered SQL)

This allows linting violations in rendered SQL to be mapped back to source positions for error reporting and fixing.

**Jinja Configuration:**

```ini
[sqlfluff:templater:jinja]
apply_dbt_builtins = True
library_path = macros/

[sqlfluff:templater:jinja:context]
my_var = "value"
my_list = [1, 2, 3]
```

### 5. Configuration System

**Location:** `src/sqlfluff/core/config/`

**Configuration Resolution Order:**

1. Defaults from `src/sqlfluff/core/default_config.cfg`
2. User config from home directory (`~/.sqlfluff`)
3. Project config from current directory upward (`.sqlfluff`, `pyproject.toml`, `setup.cfg`)
4. Inline config comments (`-- sqlfluff:rules:...`)
5. CLI overrides (`--rules`, `--exclude-rules`, etc.)

**Supported Config Formats:**

- `.sqlfluff` (INI format)
- `pyproject.toml` (under `[tool.sqlfluff]`)
- `setup.cfg` (under `[sqlfluff]`)

**Key Configuration Sections:**

```ini
[sqlfluff]
dialect = snowflake           # REQUIRED: SQL dialect
templater = jinja             # Template engine
rules = all                   # Rules to apply
exclude_rules = LT01,LT02     # Rules to exclude
max_line_length = 80
processes = 1                 # Parallel processes

[sqlfluff:indentation]
indent_unit = space
tab_space_size = 4
indented_joins = False

[sqlfluff:layout:type:comma]
spacing_before = touch
line_position = trailing

[sqlfluff:rules:capitalisation.keywords]
capitalisation_policy = upper
```

### 6. Linter Engine

**Location:** `src/sqlfluff/core/linter/`

**Key Classes:**

```python
class Linter:
    """Main linting orchestrator."""

    def lint_paths(self, paths) -> LintingResult:
        """Lint files/directories."""

    def lint_string(self, sql) -> LintedFile:
        """Lint SQL string."""

class LintedFile:
    """Represents a linted file."""

    path: str
    violations: List[SQLLintError]
    tree: BaseSegment
    templated_file: TemplatedFile
```

**Linting Process:**

1. **Discovery** - Find SQL files (respects `.sqlfluffignore`)
2. **Templating** - Process templates
3. **Lexing** - Tokenize SQL
4. **Parsing** - Build parse tree
5. **Rule Evaluation** - Apply rules to tree
6. **Fix Generation** - Generate fixes for violations
7. **Fix Application** - Apply fixes (if `--fix`)

**Parallel Execution:**

```python
# Linter uses multiprocessing for parallel file processing
with Pool(processes=config.get("processes")) as pool:
    results = pool.map(lint_file, files)
```

### 7. Plugin System

**Location:** `src/sqlfluff/core/plugin/`

**Framework:** Pluggy

**Hook Specifications:**

```python
@hookspec
def get_rules(self) -> List[Type[BaseRule]]:
    """Return rule classes provided by this plugin."""

@hookspec
def load_default_config(self) -> Dict[str, Any]:
    """Return default configuration for this plugin."""

@hookspec
def get_configs_info(self) -> Dict[str, Any]:
    """Return configuration validation info."""
```

**Plugin Registration (via `pyproject.toml`):**

```toml
[project.entry-points.sqlfluff]
my_plugin = "my_module.plugin"
```

**Example Plugin:**

```python
# File: my_plugin/__init__.py
from sqlfluff.core.plugin import hookimpl
from .rules import Rule_Custom_L001

@hookimpl
def get_rules():
    return [Rule_Custom_L001]

@hookimpl
def load_default_config():
    return {"rules": {"custom_rule": {"enabled": True}}}
```

### 8. Rust Implementation (sqlfluffrs)

**Location:** `sqlfluffrs/`

**Status:** Alpha (v0.1.0)

**Purpose:** Performance-critical components reimplemented in Rust

**Components:**

- Lexer implementation
- Dialect matchers (10+ dialects)
- Template file handling
- Token types
- Configuration handling

**Build System:** Maturin (PyO3 bindings)

**Installation:**

```bash
# Optional dependency
pip install sqlfluff[rs]

# Development build
cd sqlfluffrs
maturin develop
```

**Integration:**

The Rust implementation is optional. SQLFluff automatically uses Rust components if `sqlfluffrs` is installed, falling back to Python otherwise.

---

## Development Workflow

### Branch Strategy

- **main:** Stable release branch (protected)
- **Feature branches:** Named descriptively (`feature/add-xyz`, `fix/issue-123`)
- **Release branches:** `release/x.y.z`

### Commit Guidelines

**Format:**

```
<type>: <short summary> (#issue)

<optional detailed description>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `refactor`: Code refactoring
- `test`: Test additions/changes
- `docs`: Documentation changes
- `chore`: Build/CI changes

**Examples:**

```
feat: Add support for DuckDB COPY TO options (#7209)
fix: Correct BigQuery STRUCT recognition in CP01 (#7203)
refactor: Simplify rule evaluation loop
test: Add dialect fixtures for Snowflake MERGE
docs: Update contribution guide with plugin examples
```

### Pull Request Process

1. **Create feature branch** from `main`
2. **Make changes** following code style
3. **Run tests** locally (see Testing section)
4. **Update tests** for your changes
5. **Update docs** if needed
6. **Push and create PR**
7. **CI must pass** (tests, linting, type checking)
8. **Address review feedback**
9. **Squash merge** into main

### Pre-commit Hooks

Install pre-commit hooks for automatic checking:

```bash
tox -e pre-commit -- install

# Hooks run automatically on commit:
# - ruff (linting)
# - black (formatting)
# - mypy (type checking)
# - trailing whitespace
# - end of file fixer
```

### Release Process

**Versioning:** Semantic Versioning (MAJOR.MINOR.PATCH)

**Process:**

1. Maintainers run `Create release pull request` GitHub Action
2. Update `CHANGELOG.md` with highlights
3. Merge release PR
4. Edit draft release on GitHub
5. Publish release (creates tag, triggers PyPI/Docker publishing)

**Monthly Release Cycle:** New releases typically monthly

---

## Testing Guidelines

### Test Structure

```
test/
├── conftest.py           # Pytest fixtures
├── api/                  # API tests
├── cli/                  # CLI tests
├── core/                 # Core module tests (mirrors src/sqlfluff/core/)
├── dialects/             # Dialect tests
├── rules/                # Rule tests
└── fixtures/             # Test fixtures
    ├── dialects/         # SQL files per dialect
    ├── rules/            # YAML rule test cases
    ├── config/           # Config test files
    └── templater/        # Template test files
```

### Running Tests

```bash
# Full test suite
tox

# Specific Python version
tox -e py39

# With coverage
tox -e generate-fixture-yml,cov-init,py39,cov-report,linting,mypy

# Specific test file/directory
tox -e py39 -- test/cli
tox -e py39 -- test/cli/commands_test.py

# Specific test by keyword
tox -e py39 -- -k AL02 test

# Fast iteration (skip tox overhead)
pytest test/rules/yaml_test_cases_test.py -k LT01
```

### Test Types

#### 1. Unit Tests

Standard pytest tests in `test/` mirroring `src/` structure:

```python
# test/core/parser/lexer_test.py
def test_lexer_whitespace():
    lexer = Lexer(config=FluffConfig.from_source(...))
    result = lexer.lex("SELECT  1")
    assert len(result) == 3  # SELECT, whitespace, 1
```

#### 2. Parse Suite (Dialect Tests)

SQL files in `test/fixtures/dialects/<dialect>/` with corresponding `.yml` structure files:

```bash
# Run parse suite for all dialects
tox -e generate-fixture-yml

# Specific dialect
tox -e generate-fixture-yml -- -d snowflake

# Or with Python directly
python test/generate_parse_fixture_yml.py -d snowflake
```

**Workflow:**

1. Add `.sql` file to `test/fixtures/dialects/<dialect>/`
2. Run `generate_parse_fixture_yml.py` to generate `.yml`
3. Review and commit both files

#### 3. Rule YAML Tests

YAML-based rule tests in `test/fixtures/rules/std_rule_cases/`:

```yaml
# test/fixtures/rules/std_rule_cases/LT01.yml
rule: LT01

test_pass_trailing_whitespace:
  pass_str: SELECT 1

test_fail_trailing_whitespace:
  fail_str: "SELECT 1  \n"
  fix_str: "SELECT 1\n"
```

**Run:**

```bash
tox -e py39 -- test/rules/yaml_test_cases_test.py -k LT01
```

#### 4. Fix/Autofix Tests

Tests in `test/rules/std_fix_auto_test.py` verify rule interactions:

```bash
tox -e py39 -- test/rules/std_fix_auto_test.py
```

#### 5. dbt Templater Tests

**Requires:** Local PostgreSQL instance (see `plugins/sqlfluff-templater-dbt/test/fixtures/dbt/profiles.yml`)

```bash
tox -e dbt180-py39 -- plugins/sqlfluff-templater-dbt
```

### Test Markers

```python
# Mark dbt-specific tests
@pytest.mark.dbt
def test_dbt_ref():
    ...

# Integration tests
@pytest.mark.integration
def test_full_workflow():
    ...
```

**Run with markers:**

```bash
pytest -m "not dbt"        # Skip dbt tests
pytest -m integration      # Only integration tests
```

### Coverage Requirements

- **Target:** Near 100% coverage
- **Exclusions:** dbt plugin (tested separately)
- **CI Enforcement:** Coverage must not decrease

```bash
# Generate coverage report
tox -e cov-init,py39,cov-report
```

### Writing Good Tests

**Guidelines:**

1. **Mirror structure:** Test files mirror source files
2. **Descriptive names:** `test_<function>_<scenario>`
3. **Arrange-Act-Assert:** Clear test structure
4. **Parametrize:** Use `@pytest.mark.parametrize` for multiple cases
5. **Fixtures:** Use fixtures from `conftest.py`
6. **Isolated:** Tests should not depend on each other
7. **Fast:** Keep tests fast; use mocks for I/O

**Example:**

```python
@pytest.mark.parametrize("sql,expected_violations", [
    ("SELECT a", 0),
    ("select a", 1),  # Violation: lowercase keyword
])
def test_capitalisation_rule(sql, expected_violations):
    """Test CP01 capitalisation rule."""
    result = lint(sql, rules=["CP01"], dialect="ansi")
    assert len(result.violations) == expected_violations
```

---

## Code Style & Conventions

### Python Style

**Formatter:** Black (automatic)

```bash
black src/ test/
```

**Linter:** Ruff

```bash
ruff check src/ test/
```

**Configuration:** See `pyproject.toml`:

```toml
[tool.ruff.lint]
extend-select = ["I", "D"]  # Import sorting, docstrings
ignore = ["D107", "D105", "D418"]  # Specific docstring rules

[tool.ruff.lint.pydocstyle]
convention = "google"  # Google-style docstrings
```

### Docstring Convention

**Style:** Google

```python
def function(arg1: str, arg2: int) -> bool:
    """Short one-line description.

    Longer description if needed, explaining behavior,
    edge cases, etc.

    Args:
        arg1: Description of arg1.
        arg2: Description of arg2.

    Returns:
        Description of return value.

    Raises:
        ValueError: When invalid input provided.
    """
    pass
```

### Type Hints

**Required:** All new code must have type hints

**Checked by:** mypy (strict mode)

```python
from typing import List, Optional, Dict, Any

def parse_sql(sql: str, dialect: str) -> Optional[BaseSegment]:
    """Parse SQL string."""
    ...

# Generic types
def get_violations(file: LintedFile) -> List[SQLLintError]:
    ...

# Type aliases for clarity
ConfigDict = Dict[str, Any]
```

**Run mypy:**

```bash
tox -e mypy
```

### File Formatting

**EditorConfig** (`.editorconfig`):

- **Indent:** 4 spaces for Python, 2 for HTML/MD/JS/CSS
- **Line endings:** LF (Unix-style)
- **Charset:** UTF-8
- **Trailing whitespace:** Removed
- **Final newline:** Required
- **SQL/YAML files:** Indentation not enforced (for test fixtures)

### Import Organization

**Tool:** Ruff (isort)

**Order:**

1. Standard library
2. Third-party packages
3. SQLFluff packages (first-party)
4. Relative imports

```python
# Standard library
import os
from typing import List, Optional

# Third-party
import click
from jinja2 import Template

# SQLFluff (first-party)
from sqlfluff.core.config import FluffConfig
from sqlfluff.core.parser import BaseSegment

# Relative
from .rules import BaseRule
```

### Naming Conventions

**Files:**

- Modules: `lowercase_with_underscores.py`
- Tests: `*_test.py`
- Dialects: `dialect_<name>.py`
- Keywords: `dialect_<name>_keywords.py`

**Classes:**

- Classes: `PascalCase`
- Rules: `Rule_<Category><Number>` (e.g., `Rule_LT01`)
- Segments: `<Name>Segment` (e.g., `SelectStatementSegment`)
- Exceptions: `SQL<Name>Error`

**Functions/Variables:**

- Functions: `snake_case`
- Variables: `snake_case`
- Constants: `UPPER_CASE_WITH_UNDERSCORES`
- Private: `_leading_underscore`

### Code Organization

**Module Structure:**

```python
"""Module docstring.

Detailed description of module purpose.
"""

# Imports (grouped and sorted)
import os
from typing import List

from sqlfluff.core.config import FluffConfig

# Constants
DEFAULT_TIMEOUT = 30

# Module-level variables (if needed)
_cache: Dict[str, Any] = {}

# Classes
class MyClass:
    """Class docstring."""
    pass

# Functions
def my_function():
    """Function docstring."""
    pass

# Main execution (if applicable)
if __name__ == "__main__":
    main()
```

### Performance Considerations

1. **Avoid premature optimization** - Readable code first
2. **Profile before optimizing** - Use `cProfile`
3. **Consider Rust** - For hot paths, consider Rust implementation
4. **Cache wisely** - Use `functools.lru_cache` for expensive operations
5. **Lazy evaluation** - Load resources only when needed
6. **Multiprocessing** - Use for parallelizable operations (already in linter)

### Security Guidelines

1. **No SQL injection** - Always parameterize (though we parse, not execute)
2. **Template sandboxing** - Jinja templater uses sandboxed environment
3. **Path traversal** - Validate file paths
4. **Dependency management** - Keep dependencies updated
5. **No secrets** - Never commit secrets/credentials

---

## Common Tasks

### Adding a New Rule

**Steps:**

1. **Choose category** and next available number
2. **Create rule file** in `src/sqlfluff/rules/<category>/`
3. **Implement rule class**
4. **Add YAML test cases** in `test/fixtures/rules/std_rule_cases/`
5. **Run tests**
6. **Update documentation** in `docs/source/rules.rst`

**Example:**

```python
# src/sqlfluff/rules/layout/LT99.py
"""Implementation of Rule LT99."""

from typing import Optional, List
from sqlfluff.core.rules import BaseRule, LintResult, RuleContext
from sqlfluff.core.rules.crawlers import SegmentSeekerCrawler

class Rule_LT99(BaseRule):
    """Enforce specific layout pattern.

    **Anti-pattern**

    In this example, the layout is inconsistent.

    .. code-block:: sql

        SELECT a,b

    **Best practice**

    Use consistent spacing after commas.

    .. code-block:: sql

        SELECT a, b
    """

    groups = ("all", "layout")
    crawl_behaviour = SegmentSeekerCrawler({"select_clause"})
    is_fix_compatible = True

    def _eval(self, context: RuleContext) -> Optional[List[LintResult]]:
        """Check for layout violations."""
        # Implementation here
        return None
```

**YAML tests:**

```yaml
# test/fixtures/rules/std_rule_cases/LT99.yml
rule: LT99

test_pass_spacing:
  pass_str: SELECT a, b

test_fail_spacing:
  fail_str: SELECT a,b
  fix_str: SELECT a, b
```

**Run tests:**

```bash
tox -e py39 -- test/rules/yaml_test_cases_test.py -k LT99
```

### Adding Dialect Support

**Steps:**

1. **Create dialect file** `src/sqlfluff/dialects/dialect_<name>.py`
2. **Create keywords file** `src/sqlfluff/dialects/dialect_<name>_keywords.py`
3. **Inherit from appropriate base** (usually ANSI)
4. **Add lexer matchers** (if needed)
5. **Define grammar segments**
6. **Add test fixtures** in `test/fixtures/dialects/<name>/`
7. **Generate parse fixtures**
8. **Update Rust dialects** with `tox -e generate-rs`

**Example:**

```python
# src/sqlfluff/dialects/dialect_mynewdb.py
"""The MyNewDB dialect."""

from sqlfluff.core.dialects import load_raw_dialect
from sqlfluff.core.parser import BaseSegment, Sequence, OneOf, Ref

# Load base dialect
ansi_dialect = load_raw_dialect("ansi")

# Create new dialect
mynewdb_dialect = ansi_dialect.copy_as("mynewdb")

# Add keywords
mynewdb_dialect.sets("reserved_keywords").update([
    "MYNEWKEYWORD",
])

# Replace/add grammar
mynewdb_dialect.replace(
    SelectStatementSegment=Sequence(
        Ref("SelectClauseSegment"),
        # MyNewDB-specific syntax here
    )
)
```

### Extending Grammar

**Pattern: Add new segment type**

```python
class MyNewSegment(BaseSegment):
    """Segment for MY NEW SYNTAX."""

    type = "my_new_segment"
    match_grammar = Sequence(
        Ref("MyKeyword"),
        Ref("Expression"),
    )
```

**Pattern: Replace existing segment**

```python
# In dialect
dialect.replace(
    SelectStatementSegment=Sequence(
        Ref("SelectClauseSegment"),
        Ref("MyNewOptionalClause", optional=True),
        Ref("FromClauseSegment"),
    )
)
```

**Pattern: Extend with AnySetOf**

```python
dialect.replace(
    SelectStatementSegment=Sequence(
        Ref("SelectClauseSegment"),
        AnySetOf(  # Any combination, any order
            Ref("FromClauseSegment"),
            Ref("WhereClauseSegment"),
            Ref("GroupByClauseSegment"),
        ),
    )
)
```

### Creating a Plugin

**Structure:**

```
my-sqlfluff-plugin/
├── pyproject.toml
└── src/
    └── sqlfluff_plugin_myplugin/
        ├── __init__.py        # Plugin registration
        └── rules.py           # Rule implementations
```

**pyproject.toml:**

```toml
[project]
name = "sqlfluff-plugin-myplugin"
version = "0.1.0"

[project.entry-points.sqlfluff]
sqlfluff_myplugin = "sqlfluff_plugin_myplugin"
```

**__init__.py:**

```python
"""My SQLFluff Plugin."""

from sqlfluff.core.plugin import hookimpl
from .rules import Rule_Custom_L001, Rule_Custom_L002

@hookimpl
def get_rules():
    """Return list of plugin rules."""
    return [Rule_Custom_L001, Rule_Custom_L002]

@hookimpl
def load_default_config():
    """Return default config for plugin."""
    return {
        "rules": {
            "custom_rule": {
                "enabled": True,
                "option": "value",
            }
        }
    }
```

**Install and test:**

```bash
pip install -e ./my-sqlfluff-plugin
sqlfluff lint test.sql --dialect ansi
```

### Debugging

**Verbose Output:**

```bash
sqlfluff lint test.sql -v        # Verbose
sqlfluff lint test.sql -vv       # More verbose
sqlfluff lint test.sql -vvv      # Very verbose
```

**Parse Tree:**

```bash
sqlfluff parse test.sql --dialect snowflake
sqlfluff parse test.sql --format yaml  # YAML output
```

**Python Debugger:**

```python
# Add breakpoint in code
breakpoint()

# Or using pdb
import pdb; pdb.set_trace()
```

**Logging:**

```python
import logging

# In your code
logger = logging.getLogger("sqlfluff.rules.LT01")
logger.debug("Evaluating segment: %s", segment)
```

**Run with logging:**

```bash
SQLFLUFF_DEBUG=1 sqlfluff lint test.sql
```

### Performance Profiling

**Profile linting:**

```bash
python -m cProfile -o profile.stats -m sqlfluff.cli.commands lint test.sql

# Analyze with snakeviz
pip install snakeviz
snakeviz profile.stats
```

**Benchmark:**

```bash
time sqlfluff lint large_file.sql
```

---

## Important Files Reference

### Must-Read for Understanding Architecture

1. **`src/sqlfluff/core/parser/segments/base.py`**
   - `BaseSegment` class - foundation of parse tree
   - Segment matching, traversal, manipulation

2. **`src/sqlfluff/core/rules/base.py`**
   - `BaseRule` class - all rules inherit from this
   - Rule evaluation interface

3. **`src/sqlfluff/core/dialects/base.py`**
   - `Dialect` class - runtime grammar resolution
   - Dialect composition patterns

4. **`src/sqlfluff/core/linter/linter.py`**
   - `Linter` class - main orchestrator
   - Linting workflow

5. **`src/sqlfluff/core/parser/grammar/base.py`**
   - Grammar composition system
   - `Ref`, `Sequence`, `OneOf`, etc.

6. **`src/sqlfluff/dialects/dialect_ansi.py`**
   - Base ANSI SQL grammar
   - All dialects build on this

7. **`src/sqlfluff/utils/reflow/sequence.py`**
   - Reflow system for layout rules
   - Advanced layout fixing

### Configuration Files

1. **`pyproject.toml`**
   - Package metadata, dependencies
   - Tool configurations (ruff, mypy, pytest)
   - Entry points for plugins
   - Import linter contracts

2. **`src/sqlfluff/core/default_config.cfg`**
   - Default configuration values
   - All available options documented

3. **`tox.ini`**
   - Test environment definitions
   - Python/dbt version matrix

4. **`.editorconfig`**
   - Editor formatting rules

5. **`.pre-commit-config.yaml`**
   - Pre-commit hook definitions

### Build & CI/CD

1. **`.github/workflows/ci-tests.yml`**
   - Main CI pipeline
   - Test matrix, linting, coverage

2. **`.github/workflows/publish-sqlfluff-release-to-pypi.yaml`**
   - PyPI publishing workflow

3. **`.github/workflows/publish-sqlfluffrs-release-to-pypi.yaml`**
   - Rust package publishing

4. **`Dockerfile`**
   - Development container

5. **`Makefile`**
   - Development shortcuts

### Documentation

1. **`README.md`**
   - Project overview, getting started

2. **`CONTRIBUTING.md`**
   - Contribution guidelines
   - Development setup
   - Testing procedures

3. **`CHANGELOG.md`**
   - Release notes, breaking changes

4. **`docs/`**
   - Sphinx documentation source

### Example References

1. **`plugins/sqlfluff-plugin-example/`**
   - Example plugin implementation
   - Shows plugin pattern

2. **`src/sqlfluff/rules/layout/LT01.py`**
   - Simple, well-documented rule
   - Good starting point for new rules

3. **`src/sqlfluff/dialects/dialect_snowflake.py`**
   - Complex dialect showing inheritance
   - Many dialect-specific features

4. **`test/fixtures/rules/std_rule_cases/`**
   - YAML rule test examples
   - Shows test pattern

---

## Appendix

### Glossary

- **Segment:** Node in the parse tree (BaseSegment subclass)
- **Grammar:** Composable pattern for matching SQL syntax
- **Matcher:** Lexer component that identifies tokens
- **Dialect:** SQL syntax variant (ANSI, Snowflake, BigQuery, etc.)
- **Rule:** Linting check that evaluates parse tree
- **Fix:** Automated correction for a violation
- **Templater:** Processes templates before parsing (Jinja, dbt, etc.)
- **Slice:** Mapping between source and templated positions
- **Crawler:** Strategy for traversing parse tree
- **Reflow:** Layout adjustment system for formatting

### Useful Commands Quick Reference

```bash
# Development setup
tox -e dbt180 --devenv .venv
source .venv/bin/activate

# Run tests
tox -e py39
tox -e py39 -- -k test_name
pytest test/rules/yaml_test_cases_test.py -k LT01

# Linting
ruff check src/
black --check src/
mypy src/

# Format code
black src/ test/
ruff check --fix src/

# Generate parse fixtures
tox -e generate-fixture-yml -- -d snowflake

# Build Rust
tox -e generate-rs
tox -e build-rs

# Documentation
tox -e docbuild

# Pre-commit
tox -e pre-commit -- install
tox -e pre-commit -- run --all-files

# Docker
make build
make shell
```

### Common Error Messages

**Import Linter Violations:**

```
ImportError: Import contract violation detected
```

**Solution:** You're importing from a layer you shouldn't. Check `pyproject.toml` contracts.

**Parse Fixture Mismatch:**

```
AssertionError: Parse tree hash mismatch
```

**Solution:** Regenerate fixtures with `tox -e generate-fixture-yml`

**dbt Tests Failing:**

```
psycopg2.OperationalError: could not connect to server
```

**Solution:** Ensure PostgreSQL is running (see dbt test requirements)

### Getting Help

- **Documentation:** https://docs.sqlfluff.com
- **Slack:** https://join.slack.com/t/sqlfluff/shared_invite/...
- **GitHub Issues:** https://github.com/sqlfluff/sqlfluff/issues
- **GitHub Discussions:** For questions and ideas
- **Twitter:** @SQLFluff

### Contributing Checklist

Before submitting a PR:

- [ ] Code follows style guide (black, ruff)
- [ ] Type hints added (mypy passes)
- [ ] Tests added/updated
- [ ] Tests pass locally (`tox -e py39`)
- [ ] Parse fixtures regenerated if dialect changed
- [ ] Rust dialects regenerated if Python dialect changed
- [ ] Documentation updated if needed
- [ ] Commit messages follow convention
- [ ] Branch is up to date with main
- [ ] Pre-commit hooks pass

---

## End Notes

This guide is maintained by the SQLFluff community. If you find errors or have suggestions for improvement, please open an issue or PR.

**For AI Assistants:**

When working with this codebase, prioritize:

1. **Type Safety:** Always add type hints
2. **Test Coverage:** Write tests for all changes
3. **Documentation:** Update docs when changing behavior
4. **Architecture:** Respect layer boundaries
5. **Code Style:** Use black/ruff (automated)
6. **Conventions:** Follow existing patterns
7. **Performance:** Consider impact, but readable first
8. **Compatibility:** Maintain backward compatibility

Remember: SQLFluff values clean architecture, comprehensive testing, and user-friendly design. Contributions that align with these values are most welcome.

---

**Last Updated:** 2025-11-17
**SQLFluff Version:** 3.5.0
**Maintainers:** SQLFluff Community
