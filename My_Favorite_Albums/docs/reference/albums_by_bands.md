# albums_by_bands

Returns a list of all ranked albums by a band sorted by release year

## Usage

``` r
albums_by_bands(band.var)
```

## Arguments

- band.var:

  The name of the band or artist

## Value

Data frame containing album name, release year and rating

## Examples

``` r
albums_by_bands("Stone Temple Pilots")
#> [1] Album  Year   Rating
#> <0 rows> (or 0-length row.names)
albums_by_bands("Stereolab")
#>                    Album Year Rating
#> 1 Emperor Tomato Ketchup 1996      6
#> 2         Dots and Loops 1997      6
```
