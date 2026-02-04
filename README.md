# Production Shell Scripts

> Professional shell scripts for production environment deployment and management

## 📋 Overview

This repository contains production-grade shell scripts used for deployment, automation, and management of production environments. These scripts are designed with reliability, safety, and maintainability in mind.

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/yourusername/prod-shell-scripts.git
cd prod-shell-scripts

# Make scripts executable
chmod +x scripts/*.sh

# Run a script
./scripts/deploy.sh --help
```

## 📁 Repository Structure

```
.
├── scripts/                # Main shell scripts
│   ├── deploy.sh          # Deployment script
│   ├── backup.sh          # Backup utilities
│   └── health-check.sh    # Health monitoring
├── lib/                   # Shared libraries and functions
├── config/                # Configuration files
│   ├── prod.env.example   # Production config template
│   └── staging.env.example
├── tests/                 # Test scripts
├── docs/                  # Additional documentation
└── logs/                  # Log files (gitignored)
```

## 🔧 Available Scripts

### Deployment Scripts
- **deploy.sh** - Main deployment script for production releases
- **rollback.sh** - Safely rollback to previous version
- **pre-deploy-check.sh** - Pre-deployment validation

### Maintenance Scripts
- **backup.sh** - Automated backup utility
- **cleanup.sh** - Cleanup old logs and temporary files
- **health-check.sh** - System health monitoring

### Utility Scripts
- **setup-env.sh** - Environment setup and initialization
- **rotate-logs.sh** - Log rotation utility

## 📖 Usage

### Basic Deployment

```bash
# Standard deployment
./scripts/deploy.sh --env production --version v1.2.3

# Deployment with backup
./scripts/deploy.sh --env production --version v1.2.3 --backup

# Dry run
./scripts/deploy.sh --env production --version v1.2.3 --dry-run
```

### Configuration

1. Copy the example configuration:
   ```bash
   cp config/prod.env.example config/prod.env
   ```

2. Edit the configuration with your values:
   ```bash
   vim config/prod.env
   ```

3. Ensure proper permissions:
   ```bash
   chmod 600 config/*.env
   ```

## ⚙️ Configuration

All scripts use environment-specific configuration files located in the `config/` directory. 

**Required Environment Variables:**
- `ENVIRONMENT` - Target environment (prod, staging, dev)
- `DEPLOY_USER` - User for deployment operations
- `APP_PATH` - Application deployment path
- `BACKUP_PATH` - Backup storage location

See `config/prod.env.example` for full configuration options.

## 🛡️ Safety Features

- **Pre-flight Checks** - All scripts validate requirements before execution
- **Backup Creation** - Automatic backups before destructive operations
- **Rollback Support** - Quick rollback to previous state
- **Error Handling** - Comprehensive error detection and handling
- **Logging** - Detailed logging of all operations
- **Dry Run Mode** - Test operations without making changes

## 📝 Best Practices

1. **Always test in staging first** before running in production
2. **Review logs** after each operation
3. **Keep backups** for at least 30 days
4. **Use version tags** for deployments
5. **Document changes** in the deployment log
6. **Monitor** system health after deployments

## 🧪 Testing

Run the test suite before deploying any changes:

```bash
# Run all tests
./tests/run-tests.sh

# Run specific test
./tests/test-deploy.sh
```

## 📊 Logging

All scripts log to `logs/` directory with the following format:
- `logs/deploy-YYYY-MM-DD.log` - Deployment logs
- `logs/backup-YYYY-MM-DD.log` - Backup logs
- `logs/error.log` - Error logs

View recent logs:
```bash
tail -f logs/deploy-$(date +%Y-%m-%d).log
```

## 🚨 Troubleshooting

### Common Issues

**Permission Denied**
```bash
chmod +x scripts/*.sh
```

**Configuration Not Found**
```bash
cp config/prod.env.example config/prod.env
# Edit config/prod.env with your settings
```

**Deployment Failed**
```bash
# Check logs
cat logs/error.log

# Rollback if needed
./scripts/rollback.sh --env production
```

## 🤝 Contributing

1. Create a feature branch
2. Make your changes
3. Test thoroughly in staging
4. Submit a pull request
5. Wait for code review

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## 📜 License

[MIT License](LICENSE)

## 👥 Maintainers

- Your Name - [@yourhandle](https://github.com/yourhandle)

## 📞 Support

- Create an issue for bugs or feature requests
- Contact: your.email@example.com
- Documentation: [Wiki](https://github.com/yourusername/prod-shell-scripts/wiki)

## ⚠️ Important Notes

- **Never commit** `.env` files with sensitive data
- **Always backup** before running destructive operations
- **Test scripts** in non-production environments first
- **Review changes** carefully before merging to main

## 📚 Additional Resources

- [Shell Script Best Practices](docs/best-practices.md)
- [Deployment Runbook](docs/deployment-runbook.md)
- [Emergency Procedures](docs/emergency-procedures.md)

---

**Last Updated:** 2026-01-28
