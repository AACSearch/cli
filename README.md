# AACSearch CLI

Command Line Interface for AACSearch - Manage your search platform from the terminal.

## 🚀 Features

- **Full Platform Management**: Create, manage, and monitor your search indices
- **Interactive Mode**: Rich interactive CLI with autocompletion
- **Bulk Operations**: Import/export large datasets efficiently  
- **Real-time Monitoring**: Live search analytics and performance metrics
- **Cross-Platform**: Works on Windows, macOS, and Linux

## 📦 Installation

### Via Package Managers

```bash
# npm
npm install -g @aacsearch/cli

# Homebrew (macOS)
brew install aacsearch/tap/aacsearch

# Chocolatey (Windows)
choco install aacsearch

# Snap (Linux)
snap install aacsearch
```

### Direct Download

Download the latest binary from [releases](https://github.com/AACSearch/cli/releases).

## 🛠 Quick Start

### Authentication

```bash
# Login to your AACSearch account
aacsearch auth login

# Or set API key directly
aacsearch auth set-key YOUR_API_KEY

# Verify authentication
aacsearch auth whoami
```

### Basic Commands

```bash
# Search from command line
aacsearch search "machine learning" --limit 10

# List your indices
aacsearch index list

# Create a new index
aacsearch index create my-index --schema schema.json

# Import documents
aacsearch documents import my-index documents.json

# Get search analytics
aacsearch analytics --index my-index --last-7-days
```

## 📖 Command Reference

### Authentication

```bash
aacsearch auth login              # Interactive login
aacsearch auth logout             # Logout current user
aacsearch auth set-key <key>      # Set API key
aacsearch auth whoami             # Show current user info
```

### Index Management

```bash
aacsearch index list                    # List all indices
aacsearch index create <name>           # Create new index
aacsearch index delete <name>           # Delete index
aacsearch index info <name>             # Show index details
aacsearch index schema <name>           # Show index schema
aacsearch index update <name>           # Update index settings
```

### Document Operations

```bash
# Import documents
aacsearch documents import <index> <file>
  --format json|csv|xml           # File format
  --batch-size 1000              # Batch size for import
  --workers 4                    # Parallel workers

# Export documents  
aacsearch documents export <index> <file>
  --format json|csv|xml           # Output format
  --filter "category:tech"        # Filter criteria

# Search documents
aacsearch documents search <index> <query>
  --limit 20                     # Max results
  --output table|json            # Output format

# Delete documents
aacsearch documents delete <index> <query>
  --dry-run                      # Preview without deleting
```

### Search Operations

```bash
# Basic search
aacsearch search "query text"
  --index <name>                 # Specific index
  --limit 10                     # Result limit
  --format table|json            # Output format

# Semantic search
aacsearch search:semantic "query text"
  --threshold 0.8                # Similarity threshold
  --include-metadata             # Include result metadata

# Chat search
aacsearch search:chat "What is machine learning?"
  --context previous_context.txt # Previous context
  --stream                       # Streaming response
```

### Analytics & Monitoring

```bash
# Search analytics
aacsearch analytics
  --index <name>                 # Specific index
  --last-7-days                  # Time range
  --export analytics.csv         # Export to file

# Performance metrics
aacsearch metrics
  --live                         # Live monitoring
  --interval 5s                  # Refresh interval

# Usage statistics
aacsearch stats
  --breakdown-by-index           # Per-index breakdown
  --format table|json            # Output format
```

### Configuration

```bash
# Show current config
aacsearch config show

# Set configuration values
aacsearch config set api.timeout 30
aacsearch config set output.format json

# Reset to defaults
aacsearch config reset
```

## 🔧 Advanced Usage

### Bulk Import with Custom Mapping

```bash
# Import with custom field mapping
aacsearch documents import my-index data.csv \
  --format csv \
  --mapping "title:Title,content:Description,tags:Categories" \
  --batch-size 500 \
  --workers 8
```

### Scheduled Backups

```bash
# Create backup script
aacsearch documents export my-index backup-$(date +%Y%m%d).json
```

### Interactive Mode

```bash
# Start interactive CLI
aacsearch interactive

# Then use commands interactively:
> search "machine learning" --limit 5
> index create new-index
> documents import new-index data.json
> exit
```

### Custom Output Formatting

```bash
# JSON output with jq
aacsearch search "AI" --format json | jq '.documents[].title'

# Table output with specific columns
aacsearch index list --columns name,documents,size
```

## 🌍 Global Options

```bash
--api-key <key>          # Override API key
--organization <id>      # Organization ID
--base-url <url>         # Custom API endpoint
--timeout <seconds>      # Request timeout
--verbose                # Verbose output
--quiet                  # Suppress non-error output
--no-color               # Disable colored output
--output <format>        # Output format (table|json|yaml)
```

## ⚙️ Configuration File

Create `~/.aacsearch/config.yaml`:

```yaml
api:
  key: your-api-key
  base_url: https://api.aacsearch.com
  timeout: 30
  
output:
  format: table
  colors: true
  
import:
  batch_size: 1000
  workers: 4
```

## 🔗 Links

- [📚 Documentation](https://docs.aacsearch.com/cli)
- [🌐 AACSearch Platform](https://aacsearch.com)
- [🐛 Issues](https://github.com/AACSearch/cli/issues)
- [📋 Changelog](https://github.com/AACSearch/cli/releases)

## 📄 License

MIT © [AACSearch](https://github.com/AACSearch)