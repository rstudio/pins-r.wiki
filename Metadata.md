The `pins` project relies on two files to describe the metadata of the boards and pins, this document describes their internal structure which can help other tools and projects interoperate with pins.

### Board Metadata

Some boards natively support listing and searching datasets, like Kaggle and RStudio Connect. In those cases, `pins` makes use of their APIs to list and search pins. However, other boards like GitHub, S3, Azure, Google Cloud, DigitalOcean and local boards do not. For those cases, a [data.txt](https://data.txt) file is used to describe the contents of the board.

The `data.txt` file is just a [YAML](https://yaml.org/) file with a `path` parameter pointing to where the data is stored. In its minimal form, a board metadata file storing pins for `iris` and `mtcars` looks as follows;

```yaml
- path: iris/data.csv
- path: mtcars/data.csv
```

This is enough for the `pins` package to interoperate and access these pins; however, different boards have chosen to store additional attributes in this file. For instance, a GitHub board metadata file would look as follows for the same two datasets;

```yaml
- path: iris/data.csv
  name: iris
  rows: 150
  cols: 5
  description: This famous (Fisher's or Anderson's) iris data set gives the measurements
    in centimeters of the variables sepal length and width and petal length and width,
    respectively, for 50 flowers from each of 3 species of iris. The species are Iris
    setosa, versicolor, and virginica.
  type: table
- path: mtcars/data.csv
  name: mtcars
  rows: 32
  cols: 11
  description: The data was extracted from the 1974 Motor Trend US magazine, and comprises
    fuel consumption and 10 aspects of automobile design and performance for 32 automobiles
    (1973–74 models).
  type: table
  title: Motor Trend Car Road Tests
```

The `name`, `description`, and `title` fields are used by pins when searching or retrieving a pin by name. The `rows`, `cols`, and `type` fields are used to render a preview of the dataset in the user interface. However, these fields are optional and pins will interoperate just fine if they are not present.

### Pins Metadata

Whenever a pin is created, a `data.txt` file is also created for each pin. The purpose of this file is to describe the files associated to the pin, the type of pin and additional optional metadata to describe each pin.

For the `iris` dataset, the minimal `data.txt` file looks as follows:

```yaml
path: [ data.csv ]
```

However, this will cause the pin to be retrieved as the default pin, a file-based pin:

```r
> pin_get("iris", board = "local")
[1] "/Users/javierluraschi/Library/Caches/pins/local/iris/data.csv"
```

Instead, it is recommended to mark the data frame pins with the `type` argument set to `table`:

```yaml
path: data.csv
type: table
```

Which will cause `pins` to properly import the CSV as a data frame:

```r
> pin_get("iris", board = "local")
# A tibble: 150 x 5
   Sepal.Length Sepal.Width Petal.Length Petal.Width Species
          <dbl>       <dbl>        <dbl>       <dbl> <chr>  
 1          5.1         3.5          1.4         0.2 setosa 
 2          4.9         3            1.4         0.2 setosa 
 3          4.7         3.2          1.3         0.2 setosa 
 4          4.6         3.1          1.5         0.2 setosa 
 5          5           3.6          1.4         0.2 setosa 
 6          5.4         3.9          1.7         0.4 setosa 
 7          4.6         3.4          1.4         0.3 setosa 
 8          5           3.4          1.5         0.2 setosa 
 9          4.4         2.9          1.4         0.2 setosa 
10          4.9         3.1          1.5         0.1 setosa 
# … with 140 more rows
```

Notice that the `pins` package is extensible, so other packages could extend pins to support other types (e.g. images, plots, audio, etc.). However, at the time of this writing the ecosystem has not embraced pins extensibility yet.

Finally, there are additional optional attributes pins uses to light-up functionality in the user interface. For instance, expanding a data frame in the connections pane will cause a read of `data.txt` and retrieve the columns associated to a pin. If possible, it is encouraged to also include the `rows`, `cols`, and `columns` attributes for `table` pins; which track the total number of rows, total number of columns, and describe each column, respectively.

The following example shows what the `data.txt` file would look like for the `iris` dataset:

```yaml
path:
- data.csv
- data.rds
rows: 150
cols: 5
columns:
  Sepal.Length: numeric
  Sepal.Width: numeric
  Petal.Length: numeric
  Petal.Width: numeric
  Species: factor
type: table
```
