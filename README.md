# Zipper 🗃

Zipper is a lightweight command-line utility that helps you quickly create ZIP archives of your project directories with support for file exclusion patterns and custom output filenames.

## Features

- 📦 Create ZIP archives with a single command
- 🚫 Exclude files/directories using glob patterns
- 🏷️ Custom output filenames
- 📁 Recursively archives directories
- 🛠️ Simple and intuitive CLI interface

## Requirements

- Node.js 18 or higher
- npm or yarn package manager

## Installation

Install Zipper globally on your system:

```bash
npm install -g @rxpm/zipper
# or
yarn global add @rxpm/zipper
```

## Usage

### Basic Usage

Create a ZIP archive of the current directory:

```bash
zipper
```
This will create a zip file named `[current-directory-name]_[timestamp].zip`

### Exclude Files/Directories

Exclude specific files or directories using the `--exclude` or `-e` flag:

```bash
zipper --exclude node_modules .git .env
```

Multiple exclusions can be provided as space-separated values.

### Custom Output Filename

Specify a custom output filename with `--outfile` or `-o`:

```bash
zipper --outfile my-archive.zip
```

### Combine Options

You can combine options for more control:

```bash
zipper --exclude node_modules dist --outfile production.zip
```

## Examples

1. Archive current directory with common exclusions:
```bash
zipper --exclude node_modules dist .git .env
```

2. Create a production-ready archive:
```bash
zipper --exclude node_modules tests --outfile app-production.zip
```

## License

ISC © [Rajat Sharma](https://gitlab.com/rajatxs)
