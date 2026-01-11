Understanding Project Management in Node.js
a. Package Managers
What is a package manager?
A package manager is a tool that helps install, update, and manage external libraries or modules in a project.
It automates the process of downloading code and keeping track of versions.
Why do we need package managers in backend development?
Backend projects often depend on many libraries (e.g., database drivers, authentication tools).
Package managers simplify dependency handling and ensure consistent versions across environments.
They save time by avoiding manual downloads and setup.
Problems faced if package managers are not used
Developers would need to manually download and configure each library.
Version mismatches could break the application.
Sharing projects with teams would be difficult since dependencies wouldn’t be tracked automatically.

b. NPM (Node Package Manager)
What is NPM?
NPM is the default package manager for Node.js..
It provides access to a huge registry of reusable libraries.
Why is NPM important for Node.js applications?
It allows developers to quickly add features without reinventing the wheel.
Ensures projects can use community‑tested modules.
Provides tools for managing scripts and project workflows.
How NPM helps in managing dependencies
Tracks all installed packages in package.json.
Handles versioning and updates.
Allows installing packages globally or locally for specific projects.

c. Backend Project Initialization
What is the command used to initialize a backend (Node.js) project?
The command is:
        npm init
This sets up a new Node.js  project with configuration files.
Explain what npm init and npm init -y do
npm init: Starts an interactive setup, asking questions like project name, version, entry file, etc.
npm init -y: Skips the questions and creates a package.json file with default values.

d. Files and Folders Created After Project Initialization
package.json
Acts as the blueprint of the project.
Stores metadata (name, version, author).
Lists dependencies and scripts
Example: "dependencies": { "express": "^4.18.2" }
node_modules
Folder where all installed packages are stored.
Contains actual code for dependencies.
Can become very large because it includes sub‑dependencies.
package-lock.json
Records the exact versions of installed packages.
Ensures consistency across different environments.
Prevents issues when dependencies update unexpectedly.
Which files/folders should not be pushed to GitHub and why
node_modules:
Very large in size.
Can be regenerated using npm install.
Pushing it clutters the repository.
Which files must be committed and why
package.json:
Defines project dependencies and scripts.
Essential for others to install the same libraries.
package-lock.json:
Ensures exact versions are installed.
Prevents “works on my machine” problems.