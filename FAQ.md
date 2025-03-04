# Frequently Asked Questions

## General Questions

### What is Docker Compose Helper?
Docker Compose Helper is a web-based tool that simplifies working with Docker Compose files by analyzing them, extracting environment variables, and helping you generate proper `.env` files.

### Is Docker Compose Helper free to use?
Yes, Docker Compose Helper is completely free and open-source under the MIT license.

### Does Docker Compose Helper send my Docker Compose files to a server?
No. Docker Compose Helper runs entirely in your browser. Your Docker Compose files and variables are never sent to any server.

### Can I use Docker Compose Helper offline?
Yes! Once loaded in your browser, the application works without an internet connection. You can also host it locally.

## Technical Questions

### Which Docker Compose versions are supported?
Docker Compose Helper supports all major versions of Docker Compose file formats (version 1, 2, and 3).

### How does variable detection work?
The application scans for:
- Variables in `${VARIABLE}` syntax
- Variables with default values like `${VARIABLE:-default}`
- Variables in the `environment` sections of services

### Does Docker Compose Helper modify my files?
No. The application only reads your Docker Compose files and creates new files based on your configurations. Your original files remain untouched.

### What happens if my Docker Compose file has syntax errors?
The application will display an error message with details about the issue. You'll need to fix the syntax before you can analyze the file.

### Will my saved configurations persist after I close the browser?
Yes. Saved configurations are stored in your browser's localStorage and will be available the next time you open the application on the same device and browser.

## Usage Questions

### How do I generate a secure password?
For security-sensitive variables like database passwords, click the "Generate secure password" suggestion button.

### Can I save multiple configurations?
Yes, you can save as many different configurations as you need.

### How do I report a bug or request a feature?
Please open an issue on our [GitHub repository](https://github.com/pricootz/docker-compose-helper/issues).

### Is there a way to import an existing .env file?
Currently, this feature is not supported, but it's on our roadmap for future versions.

### Can I use environment variables from multiple Docker Compose files?
Currently, you can only analyze one Docker Compose file at a time. However, you can save configurations from different files and combine them manually.