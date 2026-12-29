# physics-files
Images and other files for CourseKata physics materials.

## Using images in notebooks

1. Upload an image to this repository and commit it to the `main` branch.
2. Use a direct (raw) URL to the image, following this pattern:

   ```text
   https://raw.githubusercontent.com/coursekata/physics-files/main/<path-to-file>
   ```

   For example, an image named `pendulum.png` in the root of the repository would have this URL:

   ```text
   https://raw.githubusercontent.com/coursekata/physics-files/main/pendulum.png
   ```

   If it is in a folder named `figures`, include the folder in the URL:

   ```text
   https://raw.githubusercontent.com/coursekata/physics-files/main/figures/pendulum.png
   ```

3. To display the image in a Markdown cell in a notebook, use:

   ```markdown
   ![Pendulum diagram](https://raw.githubusercontent.com/coursekata/physics-files/main/figures/pendulum.png)
   ```

   Or use HTML if you want to control its size:

   ```html
   <img src="https://raw.githubusercontent.com/coursekata/physics-files/main/figures/pendulum.png" alt="Pendulum diagram" width="600">
   ```

### Tips

- Use the raw URL, not the regular GitHub file-view URL (which contains `/blob/main/`).
- File and folder names are case-sensitive. Use hyphens instead of spaces for easy-to-share URLs; if a name contains spaces, encode them as `%20`.
- The example images above are illustrative; substitute the actual file path.
- The repository is public, so anyone with the URL can view an uploaded image without signing in.
- If you update an image at the same path, its URL stays the same. Cached versions may take a little time to refresh.
