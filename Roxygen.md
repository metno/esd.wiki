# Transition to Roxygen for Code Documentation

To improve the organization, maintainability, and usability of the **esd** package, we have transitioned to using **Roxygen2**, a widely adopted tool for generating documentation in R. This transition allows us to standardize the code documentation process, making it easier for developers and users to understand the functionality of the package and its individual functions.

---

## Benefits of Using Roxygen2

1. **Integrated Documentation**:
   - Documentation is written inline with the code (as comments), ensuring close proximity between the code and its explanation.
   - This eliminates redundancy and the need for separate manual edits in `.Rd` files.

2. **Automatic Updates**:
   - Roxygen2 automatically generates `.Rd` files (standard R documentation files) and keeps them synchronized with the codebase.

3. **Consistency**:
   - Standardized syntax ensures uniformity across all function documentation.
   - This format is easier to read, maintain, and extend.

4. **Ease of Use**:
   - Developers only need to annotate functions and objects with Roxygen-style comments.
   - Roxygen2 takes care of generating the corresponding documentation files when the package is built.

5. **Seamless Integration with RStudio**:
   - Roxygen2 works seamlessly with RStudio and other R development tools, aiding in package development workflows.

---

## Current Setup in **esd**

- The **Roxygen2-based setup** is now active in the **main branch** of the **esd** repository.
- For users or developers who prefer or rely on the older non-Roxygen setup, the latest version of the old structure is available in an earlier branch. This ensures backward compatibility for projects that depend on the previous setup.

---

## Using Roxygen2 with esd

#### Prerequisite:
Ensure the **Roxygen2** package is installed:
```r
install.packages("roxygen2")
```

### Workflow for Generating Documentation:
1. Clone the **esd** repository:
   ```bash
   git clone https://github.com/metno/esd.git
   ```

2. Open R and load the **Roxygen2** library:
   ```r
   library(roxygen2)
   ```

3. Run the `roxygenize()` function to generate or update the documentation files:
   ```r
   roxygenize('~/git/esd')
   ```
   - Replace `~/git/esd` with the local path to your cloned **esd** repository.
   - This command scans the codebase for Roxygen comments and automatically generates the `.Rd` documentation files in the `man/` directory.

4. Build and install the package:
   ```r
   devtools::build("path/to/esd")
   devtools::install("path/to/esd")
   ```
   - You can now use the updated **esd** library with the newly generated documentation.

---

## Example of Roxygen2 Syntax in esd

Below is an example of how a function in **esd** is documented using Roxygen2:

```r
#' Subset Climate Data
#'
#' This function extracts subsets of climate data based on specified time and spatial ranges.
#'
#' @param x An **esd** object (e.g., station, field, or trajectory).
#' @param it Time index or range (e.g., a specific year or season such as 'djf').
#' @param is Space index or range (e.g., latitude and longitude boundaries).
#' @return A subset of the original **esd** object.
#' @examples
#' data(imilast.M03)
#' subset(imilast.M03, it = 'djf', is = list(lon = c(-30, 30), lat = c(50, 70)))
#' @export
subset <- function(x, it, is) {
  # Function implementation...
}
```

### Key Elements:
1. **Title**: A brief description of the function.
2. **Description**: Explains the purpose and functionality of the function.
3. **Parameters**: Lists and explains each function argument.
4. **Return**: Describes what the function returns.
5. **Examples**: Provides example usage of the function.
6. **Export**: Marks the function for inclusion in the namespace.

Roxygen2 automatically converts this documentation into `.Rd` files, making it accessible in R through `?function_name`.

---
