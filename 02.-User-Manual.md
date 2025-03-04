# User Manual

This guide explains how to use Docker Compose Helper and all its features.

## Table of Contents
- [Basic Usage](#basic-usage)
- [Working with Variables](#working-with-variables)
- [Generating Files](#generating-files)
- [Saving Configurations](#saving-configurations)
- [Advanced Features](#advanced-features)

## Basic Usage

### Loading a Docker Compose File

There are two ways to load a Docker Compose file into the application:

1. **Upload a file**:
   - Click the "Upload File" button
   - Select your docker-compose.yml file from your computer

2. **Paste the content**:
   - Paste your Docker Compose content directly into the editor on the left side

### Analyzing the Configuration

Once your Docker Compose file is loaded, click the "Analyze Configuration" button. The application will:
1. Validate the YAML syntax
2. Extract all environment variables
3. Categorize them by type (Database, Ports, Paths, Security, etc.)
4. Display them in the right panel

## Working with Variables

### Variable Categories

Variables are automatically sorted into categories:
- **Database**: Variables related to database connections (DB_HOST, POSTGRES_USER, etc.)
- **Ports**: Variables related to port mappings
- **Paths**: Variables for file system paths and volumes
- **Security**: Sensitive variables like passwords and tokens
- **Other**: Variables that don't fit into the above categories

### Entering Values

For each variable:
1. Enter values in the input fields
2. The application validates inputs automatically (e.g., port numbers, path formats)
3. Error messages will appear beneath invalid entries

### Using Suggestions

Many common variables have suggestions:
- Click on a suggestion to automatically fill the value
- For password fields, you can click "Generate secure password" to create a strong password

### Resetting Values

- To reset a single variable to its original value, click the "Reset" button next to the modified variable
- To reset all variables in a category, click "Reset all" at the top of the category section

## Generating Files

### .env File

To generate a .env file with all variables:
1. Enter values for the variables you want to include
2. Click the "Generate .env" button
3. A .env file will be downloaded with all variables and their values

### Modified Docker Compose File

To create a Docker Compose file with variables substituted:
1. Enter values for all variables
2. Click the "Generate docker-compose" button
3. A docker-compose.modified.yml file will be downloaded with all ${VARIABLE} references replaced with actual values

## Saving Configurations

You can save configurations for future use:
1. Click the "Save" button
2. Enter a name for your configuration
3. Click "Save" in the dialog

To load a saved configuration:
1. Click on its name in the "Saved Configurations" section
2. All variables and the Docker Compose content will be restored

To delete a saved configuration:
1. Click the "×" button next to its name

## Advanced Features

### Dark Mode

Toggle between light and dark mode by clicking the moon/sun icon in the top right corner.

### Language Selection

Change the application language by selecting from the dropdown in the header.