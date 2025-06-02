## Example: Run BGC Test for 1 Year for 21 MoFlux Sites

1. **Navigate to the Actions Tab**  
   Go to the [GitHub Actions tab](https://github.com/ORNL-Ecosystem-Projects/E3SM/actions) where all available workflows are listed on the left side. See the image below for reference.

2. **Select the Workflow**  
   In the left panel, select the workflow you want to run (e.g., **Run MOF21 ELM Test**). This will open a page showing the history of runs for that workflow. Each entry corresponds to a past workflow run, and you can click any entry to view the details for that specific run.

3. **Run the Workflow**  
   To start a new run, click the **`Run workflow`** button. In the dropdown menu:
   - Select the **branch** you want to use for the workflow (either `master` or `dev`).
   - Click the green **`Run workflow`** button to trigger the workflow.
   
   **Note**: The workflow will use the `.yml` configuration from the selected branch:
   - **`master`**: This will only produce dummy output logs.
   - **`dev`**: This will run a 1-year simulation for 21 MoFlux sites.

   Below is an image showing the interface of the workflow.

![image](https://github.com/user-attachments/assets/56b2cc7b-6e8d-405b-9ba2-bb23155c497c)
