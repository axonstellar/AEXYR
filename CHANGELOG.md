# Changelog

All notable changes to Æxyr will be documented in this file.

---

## [1.6.0] — 2026-12-18
### Added
- Expanded compatibility with next-generation AI models, including models with advanced reasoning capabilities
- Reasoning Effort setting for controlling the depth of reasoning applied by supported models
- Prompt Mode setting with automatic model compatibility selection and manual configuration options
- Model compatibility notices within Agent Configuration to help users identify known limitations before starting a conversation

### Changed
- Updated default AI model selections across conversational, utility and browser automation tasks
- Improved compatibility with newer AI models available through supported inference providers
- Refined agent instructions to better accommodate differences between model generations
- Improved error reporting for unavailable models, unsupported configurations and provider restrictions

### Fixed
- Resolved compatibility issues that prevented certain newly released AI models from receiving requests correctly
- Fixed repeated inference attempts following non-recoverable provider errors
- Corrected instances where rejected requests appeared as empty agent responses
- Improved handling of model identification and provider-specific naming conventions
- Resolved platform build inconsistencies affecting supported processor architectures

---

## [1.5.0] — 2026-10-22
### Added
- Root domain certificate support, allowing services to be published directly through a primary domain without requiring a subdomain
- Domain selection controls for choosing between root domains and subdomains during certificate configuration
- Repository URL field in Project settings for associating projects with their source repositories
- Expanded on-demand installation support for application development environments and supporting packages

### Changed
- Reduced the default installation footprint by moving additional development environments to on-demand installation
- Streamlined the base distribution to retain essential platform capabilities while reducing unnecessary bundled components
- Updated agent deployment guidance to account for project-specific software requirements

### Fixed
- Corrected display issues affecting the license and end-user agreement pages
- Resolved software compatibility issues affecting platform builds and optional development environments

### Security
- Reduced the number of software components included by default, limiting unnecessary exposure to vulnerabilities in unused development environments

---

## [1.4.0] — 2026-09-09
### Added
- Neural Cortex visualizer shortcut on the welcome screen for quicker access to the knowledge graph
- Additional operational log views for platform configuration, service management and tunnel activity
- Protected certificate indicators to identify assignments essential to platform availability

### Changed
- Standardized timestamps across the platform to respect the configured Platform Time Zone
- Refreshed the welcome screen to better reflect Aexyr's neural identity and knowledge management capabilities
- Improved Server Rack service controls for more reliable startup, shutdown and restart operations
- Expanded log filtering to improve identification of informational messages and warnings across platform services

### Fixed
- Resolved false service failure notifications when stopping or restarting applications
- Corrected instances where intentionally stopped services could restart unexpectedly
- Improved shutdown handling for applications with multiple associated processes
- Fixed certificate assignment and removal errors that could occur during secure remote access
- Resolved compatibility issues with application startup configurations

### Security
- Strengthened deployment safeguards to reduce the risk of application configurations interfering with essential platform services
- Added protection against accidental removal of the platform's active certificate assignment

---

## [1.3.5] — 2026-09-07
### Added
- Neural Cortex knowledge graph: a persistent, interconnected vault of notes that grows with every task, with 3D force-directed visualization and automatic context injection
- Multi-domain SSL certificate management: support for multiple Cloudflare accounts and domains with per-certificate credential routing and automatic domain-to-service binding
- Knowledge vault ships with 92 seed notes across 10 categories, forming a baseline knowledge constellation

### Changed
- Server Rack service control commands now route through the Process Manager for reliable process lifecycle management
- Platform page loaders can be toggled off in settings for instant navigation

### Fixed
- Certificate provisioning error handling for credential file write failures
- Neural Cortex large-graph visibility (camera clipping, adaptive repulsion, velocity clamping)
- Mobile settings modal button positioning
- UI flash on page load eliminated across all visualizer pages
- Various sidebar layout, notification, and tooltip refinements

---

## [1.2.0] — 2026-08-18
### Changed
- Platform-wide visual refresh: light-mode themes for Page Builder, Files, and Terminal; avatar rebrand; theme-aware dashboard banners; login page enhancements; EULA accessibility toggle
- SiteBuild Engram prompt refinements to reduce canvas-literal reproduction bias

### Fixed
- Topology SSL/TLS subtitle now resolves dynamically via JavaScript instead of server-side placeholder

### Security
- Build pipeline hardened: all development documentation double-protected from Docker image via .dockerignore and Dockerfile deletion; dependency isolation preserved for conflicting package versions

---

## [1.1.0] — 2026-08-15
### Added
- "No Browser Agent" (NBA) chat button for skipping browser-based task verification

### Changed
- System services managed via supervisorctl; Server Rack hides system service controls from end-users
- Process detection migrated from lsof/ss to direct /proc/net/tcp kernel reads for reliability
- Service lifecycle improvements: intentional stop flags prevent auto-restart of stopped services; extended startup detection window

### Fixed
- Topology node detail panel shows live PID, uptime, CPU, and memory data
- Certificate renewal reliability using certbot certonly with force-renewal
- Agent subordinates now receive the full tools section in their system prompts
- Project services spawn as aexyr-user for proper permission management
- Trial countdown timer accuracy
- Licensed status badge display timing

### Security
- License system hardening: atomic file operations, retry logic, file locking, consolidated identification, and enhanced diagnostics
- Internal encryption key storage hardened against static analysis extraction

---

## [1.0.0] — 2026-06-01
### Released
- Initial platform release
