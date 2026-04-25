# AI Agent

This project is an AI-powered agent framework written in Python. It is designed to run, manage, and interact with Python functions and files in a modular and extensible way.

## Project Structure

- `main.py`: Entry point for the application.
- `config.py`: Configuration management for the agent.
- `prompts.py`: Prompt templates and logic.
- `call_function.py`: Handles function invocation logic.
- `functions/`: Utility functions for file operations and running Python files.
  - `get_file_content.py`: Reads file content.
  - `get_files_info.py`: Retrieves information about files.
  - `run_python_file.py`: Executes Python files.
  - `write_file_content.py`: Writes content to files.
- `calculator/`: Example package for calculator logic.
  - `main.py`: Calculator entry point.
  - `tests.py`: Calculator tests.
  - `pkg/`: Calculator implementation modules.
    - `calculator.py`: Core calculator logic.
    - `render.py`: Rendering utilities for calculator output.
- `tests.py`: Project-wide tests.
- `pyproject.toml`: Project metadata and dependencies.

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/ai-agent.git
   cd ai-agent
   ```
2. **Set up a virtual environment:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   # or, if using pyproject.toml
   pip install .
   ```
4. **Run the main application:**
   ```bash
   python main.py
   ```

## Testing

To run tests:
```bash
python tests.py
```
Or, for calculator-specific tests:
```bash
python calculator/tests.py
```

## Contributing

Contributions are welcome! Please open issues or submit pull requests for improvements and bug fixes.

## License
MIT License.

---

*Created for learning and demonstration purposes.*
