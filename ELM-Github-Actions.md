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


![image](https://github.com/user-attachments/assets/56b2cc7b-6e8d-405b-9ba2-bb23155c497c)

## Workflow Implementation

1. **Create new workflow**
In order for a workflow to be available, a `yml` file must be committed to the `master` branch in the `.github/workflows` directory. [Our Example](https://github.com/ORNL-Ecosystem-Projects/E3SM/blob/dev/.github/workflows/manual-test.yml). 
```yml
name: Run MOF21 ELM Test

on:
  pull_request:
    branches: [master]
  workflow_dispatch:
```
The `on:` describes the possible triggers for running the workflow. The `workflow_dispatch:` entry is what allows it to be run manually through the actions tab.

2. **Set Environment and Parameters**
```yml
jobs:
  ci:
    if: ${{ github.repository == 'ORNL-Ecosystem-Projects/E3SM' }}
    strategy:
      fail-fast: false
      matrix:
        test:
          - SMS_Ly1.ELM_USRDAT.I1850uELMCNPRDCTCBC.ghci-oci_gnu.elm-kilocraft
    runs-on: ubuntu-latest
    container:
      image: schwartzpd/elm-ghci:latest
```
The `matrix:` is a strategy used to run each `test` in parallel. The `ghci-oci_gnu` are the machine/compiler string to match the container's setup.  The `container` key specifies which docker container to be used for the jobs. `schwartzpd/elm-ghci:latest` is a public image on DockerHub and contains only the files needed for this testing configuration. 

3. **Define Steps**
GitHub provides certain actions to all repositories, such as the `Checkout` action that clones the repo into the docker container. The next steps define the working directory and the commands to execute.  Finally, the results are archived so the results can be examined via the workflow's log. 
```yml
steps:
      - 
        name: Checkout
        uses: actions/checkout@v4
        with:
          show-progress: false
          submodules: recursive
      - 
        name: CIME
        working-directory: cime/scripts
        run: |
          ./create_test ${{ matrix.test }} --wait --debug
      - 
        name: Artifacts
        uses: actions/upload-artifact@v4
        if: ${{ always() }}
        with:
          name: ${{ matrix.test }}
          path: |
            /projects/e3sm/scratch/${{ matrix.test }}*/TestStatus.log
            /projects/e3sm/scratch/${{ matrix.test }}*/bld/*.bldlog.*
            /projects/e3sm/scratch/${{ matrix.test }}*/run/*.log.*
            /projects/e3sm/scratch/${{ matrix.test }}*/run/*.cprnc.out
```