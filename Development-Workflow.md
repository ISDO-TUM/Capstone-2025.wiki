# Development Workflow

This page outlines the steps and best practices for setting up your development environment and contributing to the Capstone-2025 project. Adhering to this workflow ensures code quality, consistency, and a smooth collaboration process.

## 1. Project Setup

Before you can start developing, you need to set up the project on your local machine.

### Prerequisites

Ensure you have the following installed:

* Python 3.13+
* Pip (Python package installer)
* An active OpenAI API Key

### Installation Steps

1.  **Clone the repository:**
    Get a local copy of the project by running:
    ```bash
    git clone https://github.com/ISDO-TUM/Capstone-2025.git
    ```

2.  **Create and activate a virtual environment (Highly Recommended):**
    Using a virtual environment isolates project dependencies and avoids conflicts with other Python projects.
    ```bash
    cd Capstone-2025
    python -m venv .venv
    ```
    Activate it:
    * On macOS and Linux:
        ```bash
        source .venv/bin/activate
        ```
    * On Windows:
        ```bash
        .venv\Scripts\activate
        ```
    You should see `(.venv)` at the beginning of your command prompt line, indicating the virtual environment is active.

3.  **Install dependencies:**
    Install all the necessary Python packages listed in `requirements.txt`:
    ```bash
    pip install -r requirements.txt
    ```

4.  **Set up Environment Variables:**
    This project requires an OpenAI API key to interact with OpenAI services. You must set the `OPENAI_API_KEY` environment variable.

    **Option 1: Using a `.env` file (Recommended for local development)**
    * In the root directory of the project, create a new file named `.env`.
    * Open the `.env` file and add your OpenAI API key in the following format:
        ```env
        OPENAI_API_KEY="your_actual_openai_api_key_here"
        ```
    * **Important:** The `.env` file is listed in `.gitignore` and **must not** be committed to the Git repository. This is crucial for keeping your API key secret.
    * You can refer to `.env.example` to see the required environment variables.

    **Option 2: Setting system-wide environment variables**
    You can also set the `OPENAI_API_KEY` as a system environment variable. The method varies by operating system:

    * **Linux/macOS (Bash/Zsh):**
        Open your shell configuration file (e.g., `~/.bashrc`, `~/.zshrc`) and add:
        ```bash
        export OPENAI_API_KEY="your_actual_openai_api_key_here"
        ```
        Then, either restart your terminal or run `source ~/.bashrc` (or `source ~/.zshrc`).

    * **Windows (Command Prompt - for the current session only):**
        ```cmd
        set OPENAI_API_KEY="your_actual_openai_api_key_here"
        ```

    * **Windows (PowerShell - for the current session only):**
        ```powershell
        $Env:OPENAI_API_KEY="your_actual_openai_api_key_here"
        ```
    * To set it permanently on Windows, search for "environment variables" in the Start Menu and add `OPENAI_API_KEY` with your key as its value in the system or user variables section.

## 2. Contribution Workflow

Once your project is set up, follow these steps for all development work:

### a. Branching Strategy

* **Create a New Branch:** All new features, bug fixes, or other changes **must** be developed in a separate branch, not directly on `main` (or `master`).
* **Branch Naming Convention:** Use a clear and descriptive naming convention for your branches. This helps in understanding the purpose of the branch at a glance. Use the `issue-number` prefix so that it is clear to which issue the corresponding branch is:
    * `issue-65-new-login-page`
    * `issue-123-new-llm-prompt`
    ```bash
    git checkout -b issue-130-my-new-feature
    ```

### b. Naming the PR  <!-- or “Branch & PR Naming” if you prefer -->

The name of a pull-request (PR) matters because it becomes the merge commit that lands in **`main`**.  
Use the following convention so every teammate can tell—at a glance—what the change is about.

---

#### Anatomy of a PR name

[Keyword]/Short summary

**Example**

`add/new-agent-manager-framework`

---

#### Keyword

The keyword must be the very first token in the title.  
Choose one from the standard list below:

| Keyword    | Meaning                                                                                          |
|------------|--------------------------------------------------------------------------------------------------|
| **Add**        | Create a capability &mdash; e.g. feature, test, dependency.                                    |
| **Remove**     | Remove a capability &mdash; e.g. feature, test, dependency.                                    |
| **Refactor**   | Update existing code and/or perform refactoring.                                              |
| **Bugfix**     | Fix an issue &mdash; bug, typo, accident, misstatement.                                        |
| **Bump**       | Increase a version &mdash; typically a dependency upgrade.                                    |
| **Build**      | Change **only** the build process, tooling, or infrastructure.                                |
| **Document**   | Documentation-only change.                                                                    |
| **Localize**   | String and localization-related changes.                                                      |
| **Revert**     | Revert a previous commit.                                                                     |

---

### c. Development Best Practices

* **Remove Unused Imports:** Before committing your changes and creating a PR, ensure you have removed any unused imports from your code files. This keeps the codebase clean and reduces clutter.
* **Write Clear Commit Messages:** Follow standard practices for writing good commit messages. A good commit message is concise and describes the change.
* **File Naming Conventions (PEP 8):**
    * **Modules:** Module filenames (files ending in `.py`) should have short, all-lowercase names. Underscores (`_`) can be used in the module name if it improves readability.
        * Examples: `utils.py`, `data_processing.py`, `user_auth_service.py`
        * Avoid: `Utils.py`, `DataProcessing.py`, `user-auth-service.py` (hyphens are not import-friendly).
    * **Packages:** Python package names (directories containing an `__init__.py` file) should also have short, all-lowercase names. The use of underscores is generally discouraged for package names if the name is clear without them, but they are permissible.
* **Format the code:** It is essential to format the code before pushing. This ensures that fewer problems will occur when running against the CI/CD pipeline. If you are using PyCharm, you can use `Ctrl+Alt+L` on Windows\Linux machine and `Cmd+Option+L` on macOS.

### d. Pull Request (PR) Process

1.  **Push Your Branch:**
    Once your changes are complete and committed locally, push your branch to the remote repository:
    ```bash
    git push origin issue-130-my-new-feature
    ```

2.  **Create a Pull Request:**
    * Navigate to the repository on GitHub. You should see a prompt to create a PR from your recently pushed branch.
    * Ensure your PR title is clear and the description provides context for the changes, including the link to the relevant issue (e.g., "Closes #123").

3.  **CI/CD Pipeline Check:**
    * Our Continuous Integration/Continuous Deployment (CI/CD) pipeline will automatically run checks on your PR (e.g., linting, tests, build).
    * The CI/CD pipeline **must pass** before your PR can be considered for merging. If it fails, review the logs, fix the issues in your branch, and push the changes again.

4.  **Code Review:**
    * At least one other team member must review and approve your PR.
    * Address any feedback or requested changes by making further commits to your branch.

5.  **Merging:**
    * Once approved and all checks pass, your PR will be merged into the `main` branch.
    * It's good practice to delete your feature branch after the PR has been merged. GitHub often provides a button for this.

## 3. Running the Project

To run the application locally after setup and (optional) making your changes:

```bash
python app.py