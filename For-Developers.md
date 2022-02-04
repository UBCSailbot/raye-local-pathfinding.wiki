# Running tests

To run the tests, navigate to the `catkin_ws` directory and run `catkin_make run_tests`.

# Linting

To ensure that the codebase stays clean, we will be using [flake8](https://flake8.pycqa.org/en/latest/) to enforce our style guide, which is mostly based off of [pep8](https://www.python.org/dev/peps/pep-0008/). To automate most of this process, you can use [autopep8](https://github.com/hhatto/autopep8), which is a tool that automatically resolves most style issues. Example usage is shown below. Our team has agreed upon a 120 character line limit.

- Installation
    ```
    pip install flake8
    pip install --upgrade autopep8
    ```
- Usage
    ```
    autopep8 --in-place --aggressive --max-line-length 120 --aggressive <path_to_file>
    flake8 --statistics --max-line-length 120 <path_to_file>
    ```

## Setup flake8 linting on VS Code

1. Open the Command Palette (Ctrl+Shift+P) and enter and select Preferences: Open Settings (JSON)
2. This opens the settings.json file. Add the following lines somewhere after the first line and before the last line, then save it
    ```json
    "python.linting.enabled": true,
    "python.linting.flake8Enabled": true,
    "python.linting.flake8Args": [
        "--max-line-length=120",
    ],
    ```
    - These lines enables Python linting, selects the flake8 linter, and increases the maximum line length warning to 120 characters
    - If you get a warning about flake8 not being installed, click the install button, or run pip install flake8
3. It also might be helpful to set a vertical ruler at 120 characters so that you can see when you are about to go over the limit, and see trailing white spaces (another lint warning). Add the following lines to settings.json then save it
    ```json    
    "editor.rulers": [120],
    "editor.renderWhitespace": "trailing",
    ```
4. To check if everything is working, add an extra white space to a line, save the file, and check the PROBLEMS tab (Ctrl+` to open the terminal then select the PROBLEMS tab). It should look something like below

    ![image](https://user-images.githubusercontent.com/65756895/152586861-4ea220da-0de2-4391-acef-f381eaa03380.png)

# Continuous Integration

To ensure that the code continues to work as we make changes, we have setup continuous integration with CircleCI. It pulls the Dockerhub image for ROS and OMPL, sets up the workspace, and runs the lint and tests. Click [here](https://github.com/UBCSailbot/local-pathfinding/blob/master/.circleci/config.yml) to see how this is done.