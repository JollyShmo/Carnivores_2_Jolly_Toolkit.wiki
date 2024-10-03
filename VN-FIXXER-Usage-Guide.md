```markdown
# VN FIXXER Usage Guide

## Overview
**VN FIXXER** is a Python script designed to add vertex normals to OBJ files that may be missing this data. Proper vertex normals are essential for rendering 3D models correctly, especially in graphics applications.

## Getting Started

### Prerequisites
Before you start using VN FIXXER, ensure you have the following installed:
- **Python 3.x**: Download from [python.org](https://www.python.org/downloads/)
- **NumPy**: Install via pip by running the command:
  ```bash
  pip install numpy
  ```
- **PyFiglet**: Install via pip by running the command:
  ```bash
  pip install pyfiglet
  ```

### Downloading the Script
1. Clone the repository or download the VN FIXXER script directly from the [GitHub repository](https://github.com/JollyShmo/Carnivores_2_Jolly_Toolkit).

### Running the Script
1. Open a terminal or command prompt.
2. Navigate to the directory where the VN FIXXER script is located.
3. Run the script by executing:
   ```bash
   python VN_FIXXER.py
   ```

### Inputting the OBJ File
When prompted, enter the path to your OBJ file without the `.obj` extension. For example, if your file is named `model.obj`, you would enter:
```
model
```

### Output
The script will process the OBJ file and create a new file named `model_with_normals.obj` in the same directory. This new file will include the calculated vertex normals.

## Example Walkthrough

1. **Prepare Your OBJ File**:
   Ensure you have an OBJ file that needs vertex normals added. For instance, let's say you have `dinosaur.obj`.

2. **Run the Script**:
   Open your terminal and run the script:
   ```bash
   python VN_FIXXER.py
   ```

3. **Enter the File Name**:
   When prompted, input:
   ```
   dinosaur
   ```

4. **Check the Output**:
   After the script finishes running, check your directory for `dinosaur_with_normals.obj`. This file now contains the vertex normals.

## Troubleshooting

- **File Not Found Error**: If you receive an error stating the file was not found, ensure you have entered the correct path and filename (without the `.obj` extension).
- **Python Errors**: Ensure all dependencies (NumPy, PyFiglet) are installed correctly. You can reinstall them using pip if you encounter issues.

## Conclusion
Using VN FIXXER is straightforward. By following the steps outlined above, you can easily add vertex normals to your OBJ files, improving the quality of your 3D models. If you have any questions or feedback, feel free to reach out.

---

For further assistance or contributions, visit the [vg-resource thread](https://www.vg-resource.com/thread-43064.html).
```