# Repository Summary

This repository contains two main components:

1.  **`gsc.py` - Gramine Secure Container Tool**:
    A Python script designed to build, sign, and manage Docker images integrated with Gramine. Gramine is a library OS that enables running unmodified Linux applications within shielded execution environments, such as Intel SGX enclaves.
    This tool automates various tasks including:
    *   Building "graminized" Docker images from original application images.
    *   Building a "base Gramine" Docker image with the compiled Gramine runtime.
    *   Signing graminized Docker images using a provided key.
    *   Retrieving SGX-related information (like `mr_enclave`, `mr_signer`) from built Gramine-enabled Docker images.
    It supports different Linux distributions like Red Hat (UBI) and SUSE.

2.  **`start-https.js`, `start-https-2.js`, `start-https-3.js` - HTTPS Next.js Applications**:
    These JavaScript files implement Express.js/Next.js applications that serve content over HTTPS. They are configured to:
    *   Read SSL key and certificate paths from environment variables (`SSL_KEY_PATH`, `SSL_CERT_PATH`).
    *   Enforce HTTPS for all incoming requests, returning a 400 error for HTTP requests.
    These files appear to be almost identical, primarily differing in initial comments.
