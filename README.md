# concatacage

`concatacage` is a prototype tool designed to detect concatenation (interlocking) between molecular cages. It constructs molecular cage models and performs geometric intersection checks to determine if and how they overlap or concatenate.

## Description

This project provides a Jupyter Notebook script that:
1.  Constructs a molecular cage using `stk` (Supramolecular Toolkit) with a **4+6** topology.
2.  Creates a second, displaced copy of the cage.
3.  Extracts the geometry of the cage "windows" (represented as triangles).
4.  Checks for geometric intersections between the windows of the two cages to identify concatenation.
5.  Visualizes the cages and their arrangement in 3D using `matplotlib`.

## Dependencies

The script requires the following Python libraries:

*   **stk**: For constructing and manipulating molecular structures.
*   **stko**: For optimization and additional utilities.
*   **matplotlib**: For 3D visualization.
*   **numpy**: For numerical operations.
*   **jupyter**: To run the notebook.

## Installation

You can install the required dependencies using pip:

```bash
pip install stk stko matplotlib notebook numpy
```

## Usage

1.  Clone the repository or download the `Concatacage.ipynb` file.
2.  Start the Jupyter Notebook server:

    ```bash
    jupyter notebook
    ```

3.  Open `Concatacage.ipynb` in the browser interface.
4.  Run all cells in the notebook.

### Output

*   **Console Output**: The script will print messages indicating which "windows" of the two cages intersect.
    *   Example: `window1 of cage1 and window1 of cage2 intersects`
*   **Visualization**: A 3D plot of the cage triangles will be saved as `gokay2.png` in the working directory.

## License

This project is licensed under the GNU General Public License v3.0 - see the [LICENSE](LICENSE) file for details.
