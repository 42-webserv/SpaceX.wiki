## Directory List Example
* Directory Listing.html
```
<html>
  <head>
    <title>Directory Listing</title>
  </head>
  <body>
    <h1>Directory Listing</h1>
    <ul>
      <li><a href="file1.html">file1.html</a></li>
      <li><a href="file2.html">file2.html</a></li>
      <li><a href="file3.html">file3.html</a></li>
    </ul>
  </body>
</html>
```
* Directory Listing.php
```
<html>
  <body>
    <h1>Current Directory List</h1>
    <ul>
      <?php
      // Open the current directory
      $dir = opendir('.');
      // Loop through the files in the directory
      while (($file = readdir($dir)) !== false) {
        if ($file != "." && $file != "..") {
          // Print the file name as a list item
          echo "<li>$file</li>";
        }
      }
      // Close the directory
      closedir($dir);
      ?>
    </ul>
  </body>
</html>

```

---

## File Upload Example
* File Upload.html
* 1 
```
<html>
  <body>
    <form action="/upload" method="post" enctype="multipart/form-data">
      <label for="file">Select a file:</label>
      <input type="file" id="file" name="file">
      <br>
      <input type="submit" value="Upload">
    </form>
  </body>
</html>
```
* 2
```
<html>
  <body>
    <form enctype = "multipart/form-data" action = "python_script.py" method = "post">
      <p>Upload File: <input type = "file" name = "filename" /></p>
      <p><input type = "submit" value = "Upload" /></p>
    </form>
  </body>
</html>
```

---

## 

```

```
