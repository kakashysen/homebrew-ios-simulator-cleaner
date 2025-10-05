# homebrew-ios-simulator-cleaner

Homebrew tap for installing [`ios-simulator-cleaner`](https://github.com/kakashysen/ios-simulator-cleaner).

## Usage

```bash
brew tap kakashysen/ios-simulator-cleaner
brew install ios-simulator-cleaner
```

To upgrade:

```bash
brew upgrade ios-simulator-cleaner
```

## Development

Formula definitions live under `Formula/`. Update the SHA when a new tag is released:

```bash
VERSION=0.1.0
curl -L -o /tmp/ios-simulator-cleaner.tar.gz \
  "https://github.com/kakashysen/ios-simulator-cleaner/archive/refs/tags/v${VERSION}.tar.gz"
shasum -a 256 /tmp/ios-simulator-cleaner.tar.gz
```

Then bump the version/sha in `Formula/ios-simulator-cleaner.rb` and open a PR.
