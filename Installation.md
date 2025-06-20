# Installation

## Version 2.0 - Latest _Released 2025_

### Windows
```
curl --output smartling-cli.exe https://smartling-connectors-releases.s3.amazonaws.com/cli/smartling.windows.exe
```

### macOS
```
curl --output smartling-cli https://smartling-connectors-releases.s3.amazonaws.com/cli/smartling.darwin \
&& sudo chmod +x smartling-cli \
&& sudo mv smartling-cli /usr/local/bin/
```

### Linux
```
curl --output smartling-cli https://smartling-connectors-releases.s3.amazonaws.com/cli/smartling.linux \
&& sudo chmod +x smartling-cli \
&& sudo mv smartling-cli /usr/local/bin/
```

### From sources
```
go get github.com/Smartling/smartling-cli
```

## Version 1.7 - Legacy _May 4, 2020_

If you need the previous version for compatibility reasons:

### Windows
```
curl --output smartling-cli.exe https://smartling-connectors-releases.s3.amazonaws.com/cli/smartling.windows-1.7.exe
```

### macOS
```
curl --output smartling-cli https://smartling-connectors-releases.s3.amazonaws.com/cli/smartling.darwin-1.7 \
&& sudo chmod +x smartling-cli \
&& sudo mv smartling-cli /usr/local/bin/
```

### Linux
```
curl --output smartling-cli https://smartling-connectors-releases.s3.amazonaws.com/cli/smartling.linux-1.7 \
&& sudo chmod +x smartling-cli \
&& sudo mv smartling-cli /usr/local/bin/
```

## Version Compatibility

- **Version 2.0**: Recommended for all new projects. Features refactored codebase and updated command syntax.
- **Version 1.7**: Use only if you need legacy compatibility. Note that parameter quoting syntax differs between versions.
