# Documentation

## File Formats

Many object in the library can be saved as files or can be retrieved from files. This section shows the important details on how objects are stored in files.

**Some important notes:**
 - Any line starting with square (#) is regarded as comment. ( Placing all of comment lines at the beginning of the file is preferred)

### Grid

**Format:**

    <Comments>
    <Grid Size>
    <1st line of the grid>
    <2nd line of the grid>
    .
    .
    .
    <nth line of the grid>

**Example:**

    # Example 2x3 grid file
    2 3
    1 2 3
    4 5 6