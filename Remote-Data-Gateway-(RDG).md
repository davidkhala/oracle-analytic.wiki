# Analytic Platform setup
Enable RDG
- New Home -> Menu item Console --> Remote Data Connectivity --> Enable Data Gateway
    - If we disable RDG, all existing connection relying on RDG will disappear

# Agent setup
- Supported OS: Mac, Windows, Linux
- Installation binary cannot be executed as root or super user
  - `# SEVERE [1] com.oracle.cie.nextgen.launcher.Launcher - The current user is root or has superuser privilege. The Oracle Universal Installer cannot continue.`
- If `-invPtrLoc` not specified, it defaults to `/etc/oraInst.loc`

# Docs
- [Download page](https://www.oracle.com/middleware/technologies/oac-downloads.html#)
- [Install](https://www.ateam-oracle.com/post/installing-oracle-analytics-cloud-remote-data-gateway)
- [Help Center](https://docs.oracle.com/en/cloud/paas/analytics-cloud/acsds/connect-premises-data-sources-using-data-gateway.html)
- [A-team blog: RDG index](https://www.ateam-oracle.com/post/deploying-remote-data-gateway-in-oracle-analytics-cloud-for-data-visualization)
- [Install silently on Linux server](https://www.ateam-oracle.com/post/installing-oracle-analytics-cloud-remote-data-gateway-silently)
- [A-team blog: Configure](https://www.ateam-oracle.com/post/completing-the-deployment-of-remote-data-gateway-for-oracle-analytics-cloud)

