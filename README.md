# Wishew Homebrew Formulae

Homebrew tap for Wishew tools.

## Installation

```bash
brew tap wishew/formulae
```

## Available Formulae

### figma-export

Export colors, typography, icons and images from Figma to Xcode/Android projects.

This is a fork of [RedMadRobot/figma-export](https://github.com/RedMadRobot/figma-export) with added support for Figma API rate limiting.

```bash
brew install wishew/formulae/figma-export
```

#### Features (added in this fork)

- Automatic retry with exponential backoff for Figma API rate limiting
- Handle HTTP 429 (Too Many Requests) responses using the `Retry-After` header
- Graceful exit when rate limit wait time exceeds 5 minutes
