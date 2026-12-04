# band_album_count

Counts the amount of ranked albums by a given band or artist

## Usage

``` r
band_album_count(band.var)
```

## Arguments

- band.var:

  The name of the band or artist

## Value

count of ranked albums by a given band or artist

## Examples

``` r
band_album_count("Cocteau Twins")
#> [1] "Number of Albums Ranked: 0"
band_album_count("Radiohead")
#> [1] "Number of Albums Ranked: 11"
```
