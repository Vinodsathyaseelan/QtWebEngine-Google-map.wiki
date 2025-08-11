# Configuration

Config can be set via **file**, **env vars**, or **CLI flags**.

## File (`config.yaml`)
```yaml
# defaults
log_level: info
data_dir: ~/.project_name
api:
  base_url: https://api.example.com
  timeout_secs: 30
```

## Environment variables
```
PROJECT_NAME_LOG_LEVEL=debug
PROJECT_NAME_API_TIMEOUT=60
```

## Precedence
1. CLI flags (highest)
2. Env vars
3. Config file
