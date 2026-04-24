# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Nacos (Dynamic Naming and Configuration Service) is an easy-to-use platform designed for dynamic service discovery and configuration management. Version 3.1.1.

## Build Commands

```bash
# Build entire project (skip tests)
mvn -Prelease-nacos -Dmaven.test.skip=true clean install -U

# Build with Maven wrapper
./mvnw -Prelease-nacos -Dmaven.test.skip=true clean install -U

# Run all unit tests
mvn test

# Build single module
mvn clean install -pl <module_name> -am

# Run integration tests for config module
mvn -Pcit-test test

# Run integration tests for naming module
mvn -Pnit-test test
```

## Running Nacos Locally

For local development, start Nacos in standalone mode by adding JVM parameter:
```bash
-Dnacos.standalone=true
```

Main entry point: `bootstrap/src/main/java/com/alibaba/nacos/bootstrap/NacosBootstrap.java`

Deployment types (controlled by `-Dnacos.deployment.type`):
- `merged` (default) - Server + Console together
- `server` - Server only
- `console` - Console only

## Architecture

Nacos is a multi-module Maven project with Spring Boot 3.4.9, requiring JDK 17+.

### Core Modules

| Module | Purpose |
|--------|---------|
| `api` | Public API interfaces for config, naming, AI, lock; `NacosFactory` entry point for client SDK |
| `client` | Client SDK implementation (config/naming/ai remote operations) |
| `common` | Shared utilities, exception handling, package scanning |
| `config` | Configuration management core (controllers, persistence, model) |
| `naming` | Service discovery/registration core (health check, push, pojo) |
| `core` | Server core (cluster management, auth, distributed protocols, controllers) |
| `console` | Console backend REST API and web configuration |
| `console-ui` | React-based console frontend (Node 14.20.1 recommended) |
| `bootstrap` | Application entry point with Spring Boot context hierarchy |
| `persistence` | Data persistence layer (datasource, repository) |
| `consistency` | Distributed consistency protocols (Raft AP/CP, Distro) |
| `auth` | Authentication/authorization infrastructure |
| `plugin` | Plugin SPI interfaces (auth, datasource, encryption, control, trace) |
| `plugin-default-impl` | Default plugin implementations |
| `ai` | AI/MCP service support (index, service, controller) |
| `mcp-registry-adaptor` | MCP registry adapter |
| `server` | Server module container |
| `distribution` | Packaging scripts, config files, SQL schemas |

### Spring Boot Context Hierarchy

`NacosBootstrap` creates a parent-child context hierarchy:
1. `NacosServerBasicApplication` (core context, non-web)
2. `NacosServerWebApplication` (server web context, child of core)
3. `NacosConsole` (console context, child of core)
4. `NacosMcpRegistry` (MCP registry context, optional)

### Distributed Consistency

- **Raft (CP)**: Strong consistency for config data (`consistency/cp`)
- **Distro (AP)**: eventual consistency for naming data (`consistency/ap`)
- Uses SOFAJRaft for Raft implementation

### Storage

- Derby (embedded, default for standalone)
- MySQL (external, for cluster mode)
- SQL schemas in `distribution/conf/mysql-schema.sql` and `derby-schema.sql`

## Console UI Development

Located in `console-ui/`. React-based frontend.

```bash
cd console-ui

# Install dependencies (use China mirror for faster download)
npm install --registry=https://registry.npmmirror.com

# Start dev server
npm start

# Build for production
npm run build
```

Proxy config: `build/webpack.dev.conf.js` - modify `proxy.target` to point to Nacos server.

## Code Style

Follows Alibaba Java Coding Guidelines (p3c). Import into IDE:
- IDEA: `style/nacos-code-style-for-idea.xml` (Preferences → Editor → Code Style → Import Schema)
- Checkstyle: `style/NacosCheckStyle.xml` (requires version 11.0.0+ for Java 17)

PMD rulesets defined in root `pom.xml` using `p3c-pmd` dependency.

## Configuration

Main config file: `distribution/conf/application.properties`

Key configuration groups:
- `nacos.server.main.port` - Main server port (default 8848)
- `nacos.console.port` - Console port (default 8080)
- `nacos.server.contextPath` - Server context path (default `/nacos`)
- `db.*` - Database configuration for MySQL
- `nacos.core.auth.*` - Authentication settings
- `nacos.core.protocol.raft.*` - Raft protocol settings
- `nacos.core.protocol.distro.*` - Distro protocol settings
- `nacos.extension.ai.enabled` - AI module toggle
- `nacos.ai.mcp.registry.enabled` - MCP registry toggle

## Testing Conventions

- Unit tests: JUnit 5 + Mockito, standard `*Test.java` naming
- Integration tests: `*ITCase.java` (naming) or `*CITCase.java` (config)
- Test module: `test/` contains shared test infrastructure
- Individual modules have their own `src/test/java`

## PR Guidelines

From `CONTRIBUTING.md`:
- PRs must target `develop` branch
- Every PR needs a corresponding issue
- Code coverage target: 80% for new code
- Squash commits before merging
- Follow commit message conventions from git history